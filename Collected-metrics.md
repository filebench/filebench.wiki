This page describes performance metrics that Filebench collects.

During the benchmark's execution every, flowop defined in Filebench's personality file has one or more **running instances** - **one per thread**. For example, in the following workload:

```
01  define process name="readerP",instances=2 {
02    thread name="readerT",instances=3 {
03      flowop openfile name="openOP",filesetname="testF"
04      flowop readwholefile name="readOP",filesetname="testF"
05      flowop closefile name="closeOP"
06    }
07  }
```

each of the `openOP`, `readOP`, and `closeOP` flowops induce six running instances during the run - 2 processes multiplied by 3 threads.

Every flowop instance has a **type** (e.g., `openfile`, `readwholefile`, and `closefile` in the listing above). 
Filebench further classifies flowop types (and corresponding flowop instances) into several **categories**:

* **I/O**: `write`, `read`, `openfile`, `createfile`, `closefile`, `makedir`, `removedir`, `listdir`, `fsync`, `fsyncset`, `statfile`, `readwholefile`, `appendfile`, `appendfilerand`, `deletefile`, `writewholefile`;
* **Async I/O**: `aiowrite`, `aiowait`;
* **Events**: `block`, `wakeup`, `semblock`, `sempost`;
* **Composite**: (XXX: link to the composite flowops description);
* **Other**: `hog`, `delay`, `eventlimit`, `bwlimit`, `iopslimit`, `opslimit`, `finishoncount`, `finishonbytes`;

In addition, a flowop instance can have several **attributes** assigned. For this discussion only `READ` and `WRITE` attributes  are relevant. Flowop instances of types `write`, `writewholefile`, `appendfile`, and `appendfilerand` are marked with a `WRITE` attribute, while `read` and `readwholefile` instances are marked with a `READ` attribute. Other flowop types do not have these attributes set.

While running, Filebench collects several metrics for **every running flowop instance**. This is done to avoid a situation when multiple threads update the same metric and therefore would require synchronization locking. The following per-flowop-instance  metrics are collected (in `struct flowstats`):

* the number of times the flowop instance was executed (`fs_count`);
* the number of read executions (`fs_rcount`). Increases by one per execution for `READ`-marked flowops;
* the number of write executions (`fs_wcount`). Increases  by one per execution for `WRITE`-marked flowops;

* the number of bytes read and written by the flowop instance (`fs_bytes`);
* the number of bytes read (`fs_rbytes`). Increases for `READ`-marked flowops only;
* the number of bytes written (`fs_wbytes`). Increases for `WRITE`-marked flowops only;

* the total accumulated latency of the flowop in nanoseconds (`fs_total_lat`). Filebench updates this field in the following way. The timestamp is noted before and after the flowop execution. The difference is added to `fs_total_lat` metric. To obtain a timestamp, Filebench uses `gethrtime()` if it is available in the build environment and conventional `gettimeofday()` otherwise.
* maximum latency of the flowop instance (`fs_maxlat`);
* minimum latency of the flowop instance (`fs_minlat`);
* distribution of latencies in 64 buckets (0-63) (`fs_distribution`). For N greater than 0 and less than 63, the Nth bucket covers [2^(N-1); 2^N) nanosecond latencies. The zeroth bucket collects latencies smaller than 1 nanosecond. The 63rd latency bucket collects all latencies greater than or equal to 2^62 nanoseconds (XXX: seems like an overkill). This metric is collected only if [latency histogram collection is enabled](https://github.com/filebench/filebench/wiki/Workload-model-language#enable).

Filebench workload generation can be initiated by three flavors of the `run` command:

1. `run [runtime]` - runs the workload for `runtime` seconds. If `runtime` is not specified and Filebench runs in the [timeout mode](https://github.com/filebench/filebench/wiki/Workload-model-language#set-mode), then the `runtime` is set to 60 seconds. Performance metrics are printed only once in the end of the execution.

2. `psrun [period] [runtime]` - runs the workload for `runtime` seconds and prints metrics every `[period]` seconds. The metrics are not reset during the run and therefore accumulate over time.

3. `psrun -[period] [runtime]` - runs the workload for `runtime` seconds, prints metrics and **resets** them every `[period]` seconds. Therefore, printed metrics represent only the last `[period]` seconds.

Without losing generality, let's consider an example of the most common situation when the `run [runtime]` command is used. In this case, the per-flowop-instance metrics are collected throughout the whole run, never reset, and printed (in an aggregated form) only once at the end of the run. Here is an example output for the [File-server workload](https://github.com/filebench/filebench/blob/master/workloads/fileserver.f) run:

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

Although there are 50 threads defined in the File-server workload (and therefore Filebench creates 50 flowop instances for every flowop in the workload definition). Filebench does not print 50 lines for every flowop. Instead, it aggregates per-flowop-instance metrics into per-flowop metrics in the output. For example, the total number of `readfile1` flowops **across all 50 threads** was 403,705. Here is the description of all columns shown in lines 03-13, in order:

1. Flowop name
2. Total number of executions of the flowop across all threads (aggregated `fs_count`). In the above example, all flowops executed approximately the same number of times (403,748) as they ran synchronously one after another. Slight discrepancies in the numbers between different flowops come from the fact that different threads stopped execution at different flowops at the end of the run. (Not for example, that the maximum discrepancy is, as expected, below 50 - the total number of threads).
3. Flowops per second computed by dividing the aggregated execution count of the flowop across all threads (first column) by the duration of the benchmark run (60 seconds in this example).
4. Average throughput (in megabytes per second) achieved by the flowop. This metric has a non-zero value for flowops with `READ` and `WRITE` attributes only. It is computed by dividing the aggregated bytes count `fs_bytes` by the duration of the benchmark run.
5. Average latency of the flowop execution. It is computed as a division of aggregated total flowop execution time `fs_total_lat` by the total number of flowop executions (`fs_count`).
6. Finally, the numbers in the square brackets indicate the maximum (`fs_maxlat`) and minimum latencies (`fs_minlat`) across all executions of the flowop in all threads.

Line 14 ("IO Summary") contains the summary for **I/O and Async I/O** flowops only. Let's examine this line field-by-field:

* `4,440,910 ops` is the sum of all I/O and Async I/O flowop executions. In the File-server example, all flowops are in the I/O category so 4,440,910 is just the sum of the 11 numbers above. In a later example below we will show that it is not always the case.

* `74,010.535 ops/s` is the overall I/O throughput (in ops/sec) computed by dividing all I/O and Async I/O flowop executions (4,440,910) by the duration of the run (about 60 seconds).

* `6728/13457 rd/wr` is the number of executions of `READ`/`WRITE` marked flowops of I/O and Async I/O category (`fs_rcount`/`fs_wcunt`) divided by the total duration time.  In this example, `readfile1` is the only `READ`-marked flowop (6,728 = 40,370 / 60) and `appendfilerand1` and `wrtfile1` are `WRITE`-marked flowops (13,457 = (403,723 + 403,745) / 60). 

* `1774.9mb/sec` is the overall throughput of all I/O and Async I/O flowops in megabytes per second. It is computed as a division of the total number of bytes read or written (`fs_bytes`) by I/O and Async I/O flowops by the runtime.  This metric is equal to the sum of throughput fields in lines 03-13: 888.0 + 52.5 + 834.3 = 1774.9mb/s.

* The last number before the square brackets - `0.673ms/op` - is the average latency of I/O and Async I/O flowops and is computed by dividing the total latency of I/O and Async I/O flowops (`fs_total_lat`) by the number of flowop executions (`fs_count`). In this example, as all flowops were executed almost the same number of times, the metrics is roughly equal to the average latency of individual flowops:

```
(0.002+0.866+0.664+0.041+1.238+0.585+0.605+1.210+0.636+0.808+0.754) / 11 = 0.673ms/op
```
### Example of workload with non-I/O flowops and `iters=` attribute

Let's now consider an example of a workload that contains flowops of not only Sync I/O category but of other categories as well - [filemicro_writefsync](https://github.com/filebench/filebench/blob/master/workloads/filemicro_writefsync.f). This workload uses the `iters=` attribute to execute one flowop (`append-file`) more frequently than others. Specifically, [filemicro_writefsync](https://github.com/filebench/filebench/blob/master/workloads/filemicro_writefsync.f) is a single-threaded workload that writes sequentially to a single file in 8KB I/O-size units until the file reaches a 1GB size. Every 1024 writes (8MB) the thread syncs the file to disk. Here is an example output:

```
9.009: Run took 8 seconds...
9.009: Per-Operation Breakdown
finish               128ops       16ops/s   0.0mb/s    0.000ms/op [0.000ms - 0.001ms]
sync-file            128ops       16ops/s   0.0mb/s   33.065ms/op [21.598ms - 221.742ms]
append-file          131073ops    16382ops/s 128.0mb/s    0.021ms/op [0.004ms - 8.966ms]
9.009: IO Summary: 131201 ops 16397.770 ops/s 0/16382 rd/wr 128.0mb/s 0.053ms/op
9.009: Shutting down processes
```

The differences compared to the previous workload ([File-server workload](https://github.com/filebench/filebench/blob/master/workloads/fileserver.f)) are as follows:

1. `131201` operations in the "IO Summary" line do not include `128` finish flowops because they are not of the I/O category.

2. Average I/O flowop latency is `0.053ms/op`, which is not the average of `33.065ms/op` (`sync-file`) and `0.021ms/op` (`append-file`). This is because there were many more (`131201`) `append-file` operations than `sync-file` operations (`128`). So, `33.065ms/op` is the average of latencies of `131201`  `append-file` and `128` `sync-file` operation - (131,201 * 0.021 + 128 * 33.065) /  (131,201 + 128) = 0.053ms/op)

### Example of workload with several different threads

```
(XXX: todo)
```

### Example of workload with composite flowops ([createdelete-swing.f](https://github.com/filebench/filebench/blob/master/workloads/createdelete-swing.f))

```
61.043: Run took 60 seconds...
61.043: Per-Operation Breakdown
crprocwake           155ops        3ops/s   0.0mb/s    0.390ms/op [0.004ms - 14.382ms]
dodelete             155000ops     2583ops/s   0.0mb/s    0.104ms/op [0.067ms - 9.680ms]
delprocblock         155ops        3ops/s   0.0mb/s  280.512ms/op [232.126ms - 403.106ms]
crprocblock          155ops        3ops/s   0.0mb/s  105.116ms/op [85.425ms - 166.493ms]
wakeupdelproc        155ops        3ops/s   0.0mb/s    0.669ms/op [0.004ms - 13.426ms]
createandclose.crlimit 0ops        0ops/s   0.0mb/s    0.000ms/op [0.000ms - 0.000ms]
createandclose.closefile 155133ops     2585ops/s   0.0mb/s    0.003ms/op [0.001ms - 3.223ms]
createandclose.whritewholefile 155133ops     2585ops/s 1262.4mb/s    0.255ms/op [0.177ms - 9.114ms]
createandclose.createfile 155134ops     2585ops/s   0.0mb/s    0.020ms/op [0.007ms - 7.336ms]
createandclose       0ops        0ops/s   0.0mb/s    0.000ms/op [0.000ms - 0.000ms]
61.043: IO Summary: 620400 ops 10339.007 ops/s 0/2585 rd/wr 1262.4mb/s 0.096ms/op
```
### Example of workload with latency histogram

(XXX: todo)

### Todo
* Describe controlstats and per-thread stats as well.
* Explain synchronization steps
* Some per-flowop-instance counters like fs_rcount and fs_wcount seem to be redundant as flowops can be only READ or WRITE attributed. (Then why not use fs_count). However, there is a reason for that - composite flowops. Need to update this writing after we explain composite flowops (and make sure they work well).
* Link flowop types and other terms to corresponding pages (e.g., WML page with flowop types desciroption)
* all XXX marked comments above