Filebench is a file system and storage benchmark that can generate a large variety of workloads. Unlike typical benchmarks it is extremely flexible and allows to specify application's I/O behavior using its extensive [[Workload Model Language]] (WML). Users can either describe desired workloads from scratch or use (with or without modifications) workload personalities shipped with Filebench (e.g., mail-, web-, file-, and database-server workloads). Filebench is equally good for micro- and macro-benchmarking, quick to setup, and easy to use.

#### Quick start guide

To quickly introduce a new user to Filebench we use two examples that demonstrate two different typical Filebench work flows: 1) describe a user-defined workload in WML and generate the workload; 2) generate one of the predefined Filebench workloads. In both cases one first needs to install Filebench. It is as simple as cloning the repository (or downloading the tarball) and running traditional `configure`, `make`, and `make install` commands.

##### Example 1: User-defined workloads

First step is to create the description of the workload (so called workload personality) in WML language. Typically, workload personalities are stored in files with `.f` extension. In this example we describe a very simple workload consisting of two processes with three threads each. Every thread continuously opens a file, reads and then closes it. Here is the corresponding workload personality:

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

Four main entities in Filebench are _filesets_, _processes_ consisting of _threads_, and _flowops_.
In the first line we define a fileset containing 10,000 files of 16KiB size each in /tmp directory. Filebench will precreate all files before executing actual workload.

In the third and fourth lines we define two identical processes each consisting of three identical threads. Every thread in Filebench repeats flowops (operations) defined in it in a loop. Lines 05-06 describe the flowops that constitute the threads: open an file in testF fileset, read the file  completely, and close it. Finally, in the 11th line we indicate to run the workload for 60 seconds.

In more complex workloads one can define any number of filesets, multiple different processes and threads, use a variety of flowops and attributes, and more. Refer to  [complete WML vocabulary](Workload Model Language) for more details.

Assuming that the personality is saved in `readfiles.f` file, one can then generate corresponding workload by running `filebench -f readfiles.f`

##### Example 2: Pre-defined workloads

Filebench comes with several predefined workloads which are also described in WML, not differently than the workload in [Example 1](#example-1-user-defined-workloads) above. In the source code tree, workloads are located in the `workloads/` directory and are typically installed in `/usr/local/share/filebench/workloads/` during `make install` (though this can differ from one installation to another).

We do **not** recommend to use workload files from `workloads/` (or `/usr/local/share/filebench/workloads/`) directly. The main reason is that these workloads are not sized (e.g., in terms of the dataset sizes) to any particular system. E.g., the initial dataset size of webserver workload is only slightly larger than 16MiB, which is typically not what you want to test a system with, e.g., 32GiB of available cach.

So, instead, copy webserver workload to any other directory:

`cp /usr/local/share/filebench/workloads/webserver.f mywebserver.f`

Then increase the dataset size by setting the number of files (`entries` attribute of a fileset) to an appropriate value. Finally, run the workload:

`filebench -f mywebserver.f`

[[Scaling Filebench Workloads]] page contains extended discussion on how to scale Filebench workloads.

#### Support

Use GitHub's [Issues tracking system](https://github.com/filebench/filebench/issues) to ask questions about Filebench, report bugs, or request new features.



[[Features]]

# Getting and Installing Filebench

Filebench is distributed as a compressed tar-ball with sources. Download the newest version of Filebench [http://sourceforge.net/projects/filebench/ here]. Uncompress it and follow the regular procedure for building UNIX sources:

* <code>./configure</code>
* <code>make</code>
* <code>sudo make install</code>

If all of these steps complete successfully, you're ready to run Filebench. In case you run into compilation error or warning, please, report it using [http://sourceforge.net/tracker/?group_id=133644&atid=727883 Bug Tracking System].

Filebench does not have any mandatory program/library dependencies except libc. If you want command line auto-completion to work in Filebench you need to install [http://www.astro.caltech.edu/~mcs/tecla/ libtecla] prior to Filebench.

# Files in the Installation

Filebench's <code>make install</code> installs single <code>/usr/local/bin/filebench</code> binary and a number of workload personalities to <code>/usr/local/share/filebench/workloads/</code> directory.
Default installation directories might vary from distribution to distribution and you can set them to other values during <code>./config</code>uration.  Workload personalities are stored in files with <code>.f</code> extension. More than 40 pre-defined personalities are already included in Filebench package.

# Running

Filebench generates I/O operations by executing a workload personality, which defines the workload to apply to the system and might provide various tunables to customize the workload. As it was mentioned earlier, Filebench is shipped with a library of these personalities, ready to use. Below we describe a use case when one wants to use a pre-defined workload. If you want to define a new personality and run it, read [[Writing Workload Models]] page.


One can see a warning above:
* This warning informs that Filebench was not able to increase shared memory region size. You can either:
** Run Filebench as root
** Increase shared memory region size to 256MB (<code>sudo echo 268435456 > /proc/sys/kernel/randomize_va_space</code>) and ignore this warning

If one disables address space randomization and runs Filebench as root, the output looks much cleaner:

<pre>
user@host$ sudo su
[sudo] password for user:
root@host# echo 0 > /proc/sys/kernel/randomize_va_space
root@host# go_filebench 
Filebench Version 1.4.9
12102: 0.000: Allocated 170MB of shared memory
filebench> 
</pre>

As you can see, we first loaded <code>fileserver</code> personality using <code>load</code> command. Filebench located corresponding <code>.f</code> in the directory with pre-defined workloads. After that tunables of the workload personality can be set. We change the benchmark directory to <code>/mnt</code> where the file system we want to benchmark is presumably mounted. To start workload for 60 seconds we execute <code>run 60</code> command. In response, Filebench first created a file system tree with the properties defined in the personality file and then spanned all required processes and threads. After 60 seconds of the run the statistics is printed and Filebench exits.

# Non-interactively

If you wish to run Filebench in non-interactive mode, you can use <code>-f</code> option. However, you need to add '<code>run <time></code>' to the end of the workload personality file. I prefer to create a copy of original workload file for that: 

 root@host# cp /usr/local/share/filebench/workloads/fileserver.f /tmp/fileserver-noninteractive.f
 root@host# vim /tmp/fileserver-noninteractive.f '''(add 'run 60' to the end of this file)'''
 root@host# filebench -f /tmp/fileserver-noninteractive.f

After that you will see traditional Filebench output.

# Personalities

Filebench is shipped with a number of pre-defined workload personalities and it is easy to create a new one. A separate page describes all [[pre-defined personalities]].

If you want to create a new personality - read the next section.

If you would like to contribute a new personality, please do it [[Contributing Personalities | here]].

# Workload Model Language

Workload Model Language (WML) is used to define workload personalities. It is a concise text-based language that has the capability to express a variety of complex workload patterns. See [[Writing Workload Models]] page for a tutorial on how to write Filebench workload models, and the [[Filebench_Workload_Language|Workload Model Language]] page for a full description of the language syntax.

# Filebench for Programmers

Git repository for Filebench sources is '''git clone git://git.code.sf.net/p/filebench/code filebench-code'''

You can also [http://sourceforge.net/p/filebench/code/ browse the sources on the web]

See [[Filebench for Programmers]] for information on Filebench internal design.

If you want to participate in Filebench development in any way, join [http://lists.sourceforge.net/mailman/listinfo/filebench-developers Filebench Developers Mailing List]
