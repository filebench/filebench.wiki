This page describes what performance metrics Filebench collects and how.

During the benchmark's execution every flowop defined in Filebench personality file has one or more **running instances** - one per thread. For example, in the following workload:

```
01  define process name="readerP",instances=2 {
02    thread name="readerT",instances=3 {
03      flowop openfile name="openOP",filesetname="testF"
04      flowop readwholefile name="readOP",filesetname="testF"
05      flowop closefile name="closeOP"
06    }
07  }
```

each of the `openOP`, `readOP`, and `closeOP` flowops will have six running instances - 2 processes multiplied by 3 threads.

Every flowop instance has a **type** (e.g., `openfile`, `readwholefile`, and `closefile` in the listing above). 
Filebench further classifies flowop types (and corresponding flowop instances) into several **categories**:

* **I/O**: `write`, `read`, `openfile`, `createfile`, `closefile`, `makedir`, `removedir`, `listdir`, `fsync`, `fsyncset`, `statfile`, `readwholefile`, `appendfile`, `appendfilerand`, `deletefile`, `writewholefile`;
* **Async I/O**: `aiowrite`, `aiowait`;
* **Events**: `block`, `wakeup`, `semblock`, `sempost`;
* **Composite**: (XXX: link to the composite flowops description);
* **Other**: `hog`, `delay`, `eventlimit`, `bwlimit`, `iopslimit`, `opslimit`, `finishoncount`, `finishonbytes`;

In addition, a flowop instance can have several **attributes** assigned. For this discussion only `READ` and `WRITE` attributes  are relevant. Flowop instances of type `write`, `writewholefile`, `appendfile`, and `appendfilerand` are marked with `WRITE` attribute, while `read` and `readwholefile` are marked with `READ` attribute. Other flowop types do not have these attributes set.

While running, Filebench collects several metrics for **every running flowop instance**. This is done to avoid a situation when multiple threads update the same metric and therefore would require synchronization locking. The following per-flowop-instance  metrics are collected (in `struct flowstats`):

* the number of times the flowop instance was executed (`fs_count`);
* the number of read executions (`fs_rcount`). Increases by one per execution for `READ`-marked flowops;
* the number of write executions (`fs_wcount`). Increases  by one per execution for `WRITE`-marked flowops;

* the number of bytes read or written by the flowop instance (`fs_bytes`);
* the number of bytes read (`fs_rbytes`). Increases only for `READ`-marked flowops;
* the number of bytes written (`fs_wbytes`). Increases only for `WRITE`-marked flowops;

* the total accumulated latency of the flowop in nanoseconds (`fs_total_lat`). Filebench updates this field in the following way. The timestamp is noted before and after the flowop execution. The difference is added to `fs_total_lat` metric. To obtain a timestamp, Filebench uses `gethrtime()` function if it is provided by the compilation environment and conventional `gettimeofday()` otherwise.
* maximum latency of the flowop instance (`fs_maxlat`);
* minimum latency of the flowop instance (`fs_minlat`);
* distribution of latencies in 64 buckets (0-63) (`fs_distribution`). For N greater than 0 and less than 63, Nth bucket covers [2^(N-1); 2^N) nanosecond latencies. Zeroth bucket collects latencies smaller than 1 nanosecond. 63rd latency collects all latencies greater than or equal to 2^62 nanoseconds (XXX: seems like an overkill).

Filebench workload generation can be initiated by three flavors of the `run` command:

1. `run [runtime]` - runs workload for `runtime` seconds. If `runtime` is not specified and Filebench runs in the timeout mode (XXX add link to the modes), then the `runtime` is set to 60 seconds. Performance metrics are printed only once in the end of the execution.

2. `psrun [period] [runtime]` - runs workload for `runtime` seconds and prints metrics every `[period]` seconds. The metrics are not reset during the run and therefore accumulate over time.

3. `psrun -[period] [runtime]` - run workload for `runtime` seconds, print metrics and **reset** them every `[period]` seconds. Therefore, printed metrics represent only the last `[period]` seconds.

Without loosing generality, let's consider an example of the most common situation when the `run [runtime]` command is used. In this case, the earlier mentioned per-flowop-instance metrics are collected throughout the whole run, never reset, and printed only once at the end of the run. Here is an example output for the [File-server workload](https://github.com/filebench/filebench/blob/master/workloads/fileserver.f):

```
61.589: Run took 60 seconds...
61.592: Per-Operation Breakdown
statfile1            347907ops     5797ops/s   0.0mb/s    0.002ms/op [0.001ms - 3.556ms]
deletefile1          347907ops     5797ops/s   0.0mb/s    0.996ms/op [0.013ms - 334.776ms]
closefile3           347911ops     5797ops/s   0.0mb/s    0.773ms/op [0.001ms - 19.064ms]
readfile1            347912ops     5797ops/s 766.5mb/s    0.042ms/op [0.001ms - 11.889ms]
openfile2            347913ops     5797ops/s   0.0mb/s    1.462ms/op [0.006ms - 190.522ms]
closefile2           347917ops     5797ops/s   0.0mb/s    0.691ms/op [0.001ms - 19.087ms]
appendfilerand1      347925ops     5797ops/s  45.3mb/s    0.713ms/op [0.004ms - 18.998ms]
openfile1            347927ops     5797ops/s   0.0mb/s    1.420ms/op [0.006ms - 177.196ms]
closefile1           347941ops     5798ops/s   0.0mb/s    0.734ms/op [0.001ms - 19.047ms]
wrtfile1             347947ops     5798ops/s 719.4mb/s    0.901ms/op [0.007ms - 19.103ms]
createfile1          347953ops     5798ops/s   0.0mb/s    0.846ms/op [0.009ms - 176.711ms]
61.592: IO Summary: 3827160 ops 63771.324 ops/s 5797/11595 rd/wr 1531.2mb/s 2.860ms/op
61.592: Shutting down processes
```
Thought there were 50 threads defined in File-server workload (and therefore 50 flowop instances for every flowop in workload definition) Filenbench rolled up all statistics into per-flowop counters. Filebench does it by summing up statistics across all instances of the corresponding flowop. E.g., the second column shows the total number of executions of all instances of any given flowop. E.g., `readfile1` was executed 83,357 times in total, across *all* flowop instances (i.e., all flowops). Here is the description of all columns:

1. Flowop name
2. Total number of executions of this flowop (rolled-up `fs_count`)
3. Flowops per second computed by dividing the total execution count for a flowop `fs_count` by the duration of the whole benchmark.
4. Megabytes per second done by flowop, computed by deviding the total bytes count `fs_bytes`by the duration of the whole benchmark
5. Average latency of per flowop execution. Computed by the rolled-up total flowop execution time `fs_total_lat` (rolled-up) divided by the total number of flowop executions (`fs_count`)
6. The numbers in the bracket show the minimum and maximum latencies for this flowop (across all instances).

Last thing to understand is IO Summary line. 916,927 is the sum of all *IO* and *AIO* flowop executions. (In this example, all flowops except `finish` are of IO category). 1672.077 is computed by deviding all *IO* and *AIO* executions (916,927) by the duration of the run (548 seconds). `152/304 rd/wr` is the number of `READ` and `WRITE` marked operations of *IO* and *AIO* type (`fs_rcount and `fs_wcunt`), divided by the total duration time.  In this case, only `readfile1` is a `READ` marked IO operations (152 = 83,357 / 548) and `appendfilerand1` and `wrtfile1` are `WRITE`-marked IO operations: (304 = (83,357 + 83,357) / 548). `39.3mb/sec` is computed by the total number of bytes read or written (`fs_bytes`) for IO and AIO operations.

Finally, the last number - 109.934ms/op - is computed by dividing the total latency of *all* operations by the number of reads (`fs_rcount`) plius writes (`fs_wcount`). E.g., in this case the total latency is the sum of all individual latencies devided multiplied by the operations: 

```
0.000+1.296+9.052+0.004+205.664+1.411+0.002+28.594+4.113+0.004+0.224+76.439 = 326.803
326.803×83357 = 27241317.671
27241317.671÷(3×83357) = 108.934333333
```
_**This seems to be a clear bug, as we take *all* operations total latency but only divide by the number of data operations (that do reads and writes).**_

---

### Scratch Area
* Describe controlstats and per-thread stats as well.
* `createfile` does not write to a file, so not marked with `WRITE` attribute
* explain synchronization steps
* Some per-flowop-instance counters lik (fs_rcount and fs_wcount) seem to be redundant as flowops can be only READ or WRITE attributed. (Then why not use fs_count). However, there is a reason for that - composite flowops. Need to update this writing after we explain composite flowops (and make sure they work well).