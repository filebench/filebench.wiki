API & Design
When a cvar of type <mytype> is defined, Filebench looks for a library with the name <mytype>.so in the directory fbbasepath/cvar/. Filebench loads the library using dlopen() (provided that it was not loaded before) and then calls dlsym() to obtain handles for specific API functions.

Delete this content
	
	
	
	
	
	
S.no.
	
Entry point
	
Implementation
	
Functionality Description
	
Return
	
1
	
int
cvar_module_init();
	
Optional.
	
Initialize the state of the library supporting the custom variable. cvar_module_init is the first function to be invoked when a custom variable module is loaded.
	
Return 0 on success and a non-zero error code on failure.
	
2
	
void
*cvar_alloc_handle(
const char *cvar_parameters,
void (*cvar_malloc)(size_t size), void (*cvar_free)(void *ptr));
	
Mandatory.
	
Allocate a new custom variable handle. A handle is subsequently used to generate values. Memory required for initializing the handle must be allocated using argument cvar_malloc only. Libraries can use cvar_free to clean up memory allocated by cvar_malloc in case construction of the handle fails. Libraries must not store references to cvar_malloc and cvar_free for later use.
	
Return a non NULL handle on success and a NULL handle on error.
	
3
	
int
cvar_revalidate_handle(
void *cvar_handle);
	
Optional.
	
Re-validate a previously allocated handle. Filebench will always re-validate handles that were not allocated in the current process before use in the current process.
	
Return 0 on success and a non-zero error code on failure to re-validate existing handle.
	
4
	
int
cvar_next_value(
void *cvar_handle,
double *value);
	
Mandatory.
	
Called every time a new value of the custom variable is required. On success, argument value is initialized to the next value of the variable whose state is in handle.
	
Return 0 on success and non zero on error.
	
5
	
void
cvar_free_handle(
void *cvar_handle,
void (*cvar_free)(void *ptr));
	
Optional.
	
Called when an existing custom variable has to be destroyed. Use function cvar_free to free up memory allocated for cvar_handle. If cvar_free_handle is not implemented, Filebench will invoke a cvar_free directly on cvar_handle.
Note: cvar_free_handle may not be called at all, i.e., Filebench may choose to quit without invoking free_handle.
	
None.
	
6
	
void
cvar_module_exit();
	
Optional.
	
Invoked before unloading the module.
Note:

    cvar_module_exit will never be invoked if cvar_module_init failed.
    cvar_module_exit may not be called at all, i.e., Filebench may choose to quit without invoking cvar_module_exit.

	
None
	
7
	
const char
*cvar_usage();
	
Optional.
	
Show usage, including information on the list of parameters supported and the format of the parameter string.
	
Return a non-null, formatted string to be displayed on screen.
	
8
	
const char
*cvar_version();
	
Optional.
	
Show version.
	
Return a non-null version string.

If any of the library functions fail for some reason, it is the responsibility of the library itself to print an appropriate error message to stderr. Every worker process calls dlopen() and dlsym() before it starts producing appropriate workload. Cvar states are stored in the shared memory region and are passed to the specific function when needed. Synchronisation is done by Filebench using a mutex. Notice that there might be multiple definitions of different variables with the same type. Each variable will have its own state. min, max and round functionality are implemented by Filebench.