## Filebench 1.5 stable release

* TODO

## Assorter pool of tasks

### Code

* Custom variables (cvars) should completely replace older, duplicate functionality (e.g. `gamma_dist.c`, `gamma_dist.h`)
  * How do we work with tabular distributions?
    * Use floating points in describing probabilities in tabular distribution
  * How do we go around dirgamma?
* Predictable random numbers (seed=) for reproducible experiments
* Cleanup README, README_COND_COMP, NEWS, AUTHORS and maybe other related files
* Support floating-point constants and variables
* Review shipped workload personalities
* Add offset parameter
* Review ioprio support
* Create and start using functional and regression testing infrastructure
* Revisit part-by-part Filebench execution flows (e.g., create-fileset, create-proc, stat_snap)
* Support and test Solaris and FreeBSD
* Fix oltp.f workload
* Why do we use -D_REENTRANT?
* Directory tree related
  * leafdirs attributes for filesets does not work correctly: entry names for files collide with entry names for leafdirs. Is this problem still there?
  * fs_dirwidth, fs_digamma, fs_dirdepth_rv, etc. are confusing. Simplify.
  * How do we go around dirgamma?
* Resurrect multi-client support
* Check aio_read/write() flowops
* Verify how reuse flag works
* Revisit variable handling
  * Free randdist, string, and cvar when reassigning a variable
* Add integrity checking support
* Hanging bug reported by Erez and students (see mailbox)

### Web

* Bring github wiki uptodate
   * Bring WML page uptodate
* Complete the list of papers that used Filebench