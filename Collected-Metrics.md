On this page we describe what performance metrics Filebench collects and how does it do it.

During the benchmark execution every flowop defined in Filebench personality file has one several running instances: one per thread. E.g, in the following workload:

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

Second, every flowop instance has a type (e.g, `read`, `readwholefile`, `write`, `writewholefile`, `create`, etc.). 
Filebench classifies flowop types (and corresponding flowop instances) in several categories:

* I/O: `write`, `read`, `openfile`, `createfile`, `closefile`, `makedir`, `removedir`, `listdir`, `fsync`, `fsyncset`, `statfile`, `readwholefile`, `appendfile`, `appendfilerand`, `deletefile`, `writewholefile`, 
* Async I/O: `aiowrite`, `aiowait`
* Sync event: `block`, `wakeup`, `semblock`, `sempost`
* Composite: \XXX: link to composite flowops description)
* Other: `hog`, `delay`, `eventlimit`, `bwlimit`, `iopslimit`, `opslimit`, `finishoncount`, `finishonbytes`

In addition, every flowop type can have a number of attributes. For, this discussion only `READ` and `WRITE` attributes  are relevant. `write`, `writewholefile`, `appendfile`, and `appendfilerand` are marked with `WRITE` attribute while `read` and `readwholefile` are marked with `READ` attribute. Other flowops do not have these attributes set.

Third, Filebench collects elementary metrics for **every** running flowop instance. The following per-flowop-instance elementary metrics are collected (struct flowstats):

* the number of executions (fs_count)
* the number of read executions (fs_rcount) - increases only for `READ` marked flowops.
* the number of write executions (fs_wcount) - increases only for `WRITE` marked flowops.
* the number of bytes read or written (fs_bytes)
* 


=== Scratch Area ===
* Describe controlstats and per-thread stats as well.
* `createfile` does not write to a file, so not marked with `WRITE` attribute