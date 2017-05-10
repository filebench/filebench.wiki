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

* the number of bytes read and written by the flowop instance (`fs_bytes`);
* the number of bytes read (`fs_rbytes`). Increases for `READ`-marked flowops only;
* the number of bytes written (`fs_wbytes`). Increases for `WRITE`-marked flowops only;

* the total accumulated latency of the flowop in nanoseconds (`fs_total_lat`). Filebench updates this field in the following way. The timestamp is noted before and after the flowop execution. The difference is added to `fs_total_lat` metric. To obtain a timestamp, Filebench uses `gethrtime()` function if it is available in the build environment and conventional `gettimeofday()` otherwise.
* maximum latency of the flowop instance (`fs_maxlat`);
* minimum latency of the flowop instance (`fs_minlat`);
* distribution of latencies in 64 buckets (0-63) (`fs_distribution`). For N greater than 0 and less than 63, Nth bucket covers [2^(N-1); 2^N) nanosecond latencies. Zeroth bucket collects latencies smaller than 1 nanosecond. 63rd latency collects all latencies greater than or equal to 2^62 nanoseconds (XXX: seems like an overkill). This metric is collected only if [latency histogram connection is enabled](https://github.com/filebench/filebench/wiki/Workload-model-language#enable).

Filebench workload generation can be initiated by three flavors of the `run` command:

1. `run [runtime]` - runs workload for `runtime` seconds. If `runtime` is not specified and Filebench runs in the [timeout mode](https://github.com/filebench/filebench/wiki/Workload-model-language#set-mode), then the `runtime` is set to 60 seconds. Performance metrics are printed only once in the end of the execution.

2. `psrun [period] [runtime]` - runs workload for `runtime` seconds and prints metrics every `[period]` seconds. The metrics are not reset during the run and therefore accumulate over time.

3. `psrun -[period] [runtime]` - run workload for `runtime` seconds, print metrics and **reset** them every `[period]` seconds. Therefore, printed metrics represent only the last `[period]` seconds.

Without loosing generality, let's consider an example of the most common situation when the `run [runtime]` command is used. In this case, the per-flowop-instance metrics are collected throughout the whole run, never reset, and printed (in an aggregated form) only once at the end of the run. Here is an example output for the [File-server workload](https://github.com/filebench/filebench/blob/master/workloads/fileserver.f) run:

```
01| 61.853: Run took 60 seconds...
02| 61.855: Per-Operation Breakdown
03| statfile1            403700ops     6728ops/s   0.0mb/s    0.002ms/op [0.001ms - 2.320ms]
04| deletefile1          403700ops     6728ops/s   0.0mb/s    0.866ms/op [0.021ms - 244.148ms]
05| closefile3           403702ops     6728ops/s   0.0mb/s    0.664ms/op [0.001ms - 10.680ms]
06| readfile1            403705ops     6728ops/s 888.0mb/s    0.041ms/op [0.001ms - 7.077ms]
07| openfile2            403706ops     6728ops/s   0.0mb/s    1.238ms/op [0.005ms - 19.114ms]
08| closefile2           403715ops     6728ops/s   0.0mb/s    0.585ms/op [0.001ms - 13.162ms]
09| appendfilerand1      403723ops     6728ops/s  52.5mb/s    0.605ms/op [0.000ms - 10.248ms]
10| openfile1            403728ops     6728ops/s   0.0mb/s    1.210ms/op [0.007ms - 16.119ms]
11| closefile1           403738ops     6729ops/s   0.0mb/s    0.636ms/op [0.001ms - 13.222ms]
12| wrtfile1             403745ops     6729ops/s 834.3mb/s    0.808ms/op [0.012ms - 16.785ms]
13| createfile1          403748ops     6729ops/s   0.0mb/s    0.754ms/op [0.012ms - 16.790ms]
14| 61.855: IO Summary: 4440910 ops 74010.535 ops/s 6728/13457 rd/wr 1774.9mb/s 0.673ms/op
15| 61.855: Shutting down processes
```

Though there are 50 threads defined in File-server workload (and therefore Filebench creates 50 flowop instances for every flowop in the workload definition) Filebench does not print 50 lines for every flowop. Instead, it aggregates per-flowop-instance metrics into per-flowop metrics in the output. For example, the total number of `readfile1` flowops **across all 50 threads** was 403,705. Here is the description of all columns in lines 03-13:

1. Flowop name
2. Total number of executions of the flowop across all threads (aggregated `fs_count`). In the above example, all flowops executed approximately same number of times (403,748) as they ran synchronously one after another. Slight discrepancy in the numbers between different flowops come from the fact that different threads stopped execution at different flowops at the end of the run. (Notice, in this example the maximum discrepancy is, as expected, below 50 - the total number of threads).
3. Flowops per second computed by dividing the aggregated execution count of the flowop across all threads (first column) by the duration of the benchmark run (60 seconds in this example).
4. Megabytes per second done by the flowop. This metric has a non-zero valu for flowops with `READ` and `WRITE` attributes  only. It is computed by dividing the aggregated bytes count `fs_bytes` by the duration of the benchmark run.
5. Average latency of the flowop execution. Computed by the aggregated total flowop execution time `fs_total_lat`  divided by the total number of flowop executions (`fs_count`).

Now, let's examine the line 14 ("IO Summary"). 4,440,910 is the sum of all **I/O** and **Async I/O** flowop executions. In File-server example, all flowops are in I/O category so 4,440,910 is just the sum of 11 numbers above (roughly 11 * 
403,700). In the later example we will show that it is not always the case.

1672.077 is computed by deviding all *IO* and *AIO* executions (916,927) by the duration of the run (548 seconds). `152/304 rd/wr` is the number of `READ` and `WRITE` marked operations of *IO* and *AIO* type (`fs_rcount and `fs_wcunt`), divided by the total duration time.  In this case, only `readfile1` is a `READ` marked IO operations (152 = 83,357 / 548) and `appendfilerand1` and `wrtfile1` are `WRITE`-marked IO operations: (304 = (83,357 + 83,357) / 548). `39.3mb/sec` is computed by the total number of bytes read or written (`fs_bytes`) for IO and AIO operations.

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
* give a lathist example
* example with multiple threads and iters.