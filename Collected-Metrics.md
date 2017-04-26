This page describes what performance metrics does Filebench collect and how.

During the benchmark execution every flowop defined in Filebench personality file has one or several running instances: one per thread. E.g., in the following workload:

```
01  define fileset name="testF",entries=10000,filesize=16k,prealloc,path="/tmp"
02
03  define process name="readerP",instances=2 {
04    thread name="readerT",instances=3 {
05      flowop openfile name="openOP",filesetname="testF"
06      flowop readwholefile name="readOP",filesetname="testF"
07      flowop closefile name="closeOP"
08    }
09  }
10
11  run 60
```

each of `openOP`, `readOP`, and `closeOP` flowops will have six *running instances* (2 processes * 3 threads = 6 threads in total).

Every flowop instance has a type (e.g, `read`, `readwholefile`, `write`, `writewholefile`, `create`, etc.). 
Filebench further classifies flowop types (and corresponding flowop instances) in several categories:

* **I/O**: `write`, `read`, `openfile`, `createfile`, `closefile`, `makedir`, `removedir`, `listdir`, `fsync`, `fsyncset`, `statfile`, `readwholefile`, `appendfile`, `appendfilerand`, `deletefile`, `writewholefile`.
* **Async I/O**: `aiowrite`, `aiowait`;
* **Events**: `block`, `wakeup`, `semblock`, `sempost`;
* **Composite**: XXX: link to the composite flowops description;
* **Other**: `hog`, `delay`, `eventlimit`, `bwlimit`, `iopslimit`, `opslimit`, `finishoncount`, `finishonbytes`;

In addition, a flowop instance can have a number of attributes attached. For this discussion only `READ` and `WRITE` attributes  are relevant. Flowop instances of type `write`, `writewholefile`, `appendfile`, and `appendfilerand` are marked with `WRITE` attribute, while `read` and `readwholefile` are marked with `READ` attribute. Other flowop types do not have these attributes set.

Filebench collects elementary metrics for **every** running flowop instance. The following per-flowop-instance  metrics are collected (`struct flowstats`):

* the number of times the flowop was executed (`fs_count`);
* the number of reads (`fs_rcount`) - increases by one per execution only for `READ`-marked flowops;
* the number of writes (fs_wcount) - increases  by one  per execution only for `WRITE`-marked flowops;

* the number of bytes read or written (`fs_bytes`);
* the number of bytes read (`fs_rbytes`);
* the number of bytes written (`fs_wbytes`);

* total cumulative time the flowop was executed in nanoseconds (`fs_total_lat`)
* maximum latency of the flowop instance (`fs_maxlat`)
* minimum latency of the flowop instance (`fs_minlat`)
* distribution of latencies in 64 buckets (0-63) (`fs_distribution`). For N > 0, Nth bucket covers [2^(N-1); 2^N] latency

Depending on which command was used to start the workload (`run <runtime>`, `psrun <period> <runtime>`, or `psrun -<period> <runtime>) the output and collection varies. Let's first consider the situation when `run <runtime>` command is used. In this case all above metrics are collected thought the whole run (never reset) and printed only once at the end of the run.

Here is an example output: 

[[images/output-example.png]]


---

### Scratch Area
* Describe controlstats and per-thread stats as well.
* `createfile` does not write to a file, so not marked with `WRITE` attribute
* explain synchronization steps