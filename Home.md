# Introduction

Filebench is a file system and storage benchmark that allows to generate a large variety of workloads. Unlike typical benchmarks it is very flexible and allows to minutely specify (any) applications' behaviour using extensive [[Workload Model Language]] (WML). Filebench uses loadable workload personalities to allow easy emulation of complex applications (e.g., mail, web, file, and database servers). Filebench is quick to set up and easy to use compared to deploying real applications.  It is also a handy tool for micro-benchmarking. 

# Features

Filebench includes many features to facilitate file system benchmarking:

* Multiple workload types support via loadable personalities
* Ships with more than 40 pre-defined personalities, including the one that describe mail, web, file, and database servers behaviour
* Easy to add new personalities using reach Workload Model Language (WML)
* Multi-process and multi-thread workload support
* Configurable directory hierarchies with depth, width, and file sizes set to given statistical distributions
* Support of asynchronous I/O and process synchronization primitives 
* Integrated statistics for throughput, latency, and CPU cycle counts per system call
* Tested on Linux, FreeBSD, and Solaris platforms (should work for any POSIX-compliant Operating System)

# Support

* If you encounter problems while using Filebench, use our [http://sourceforge.net/projects/filebench/forums/forum/452997 Help Forum]
* If you think that you found a BUG, please report it using [http://sourceforge.net/tracker/?group_id=133644&atid=727883 Bug Tracking System]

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
