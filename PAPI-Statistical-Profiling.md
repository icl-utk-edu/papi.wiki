# Statistical Profiling
Statistical Profiling involves periodically interrupting a running program and examining the program counter at the time of the interruption. If this is done for a reasonable number of interrupting intervals, the resulting program counter distribution will be statistically representative of the execution profile of the program with respect to the interrupting event. Performance tools like UNIX prof, sample the program address with respect to time and hash the value into a histogram. At program completion, the histogram is analyzed and associated with symbolic information contained in the executable. GNU prof in conjunction with the –p option of the GCC compiler performs exactly this analysis using the process time as the interrupting trigger. PAPI aims to generalize this functionality so that a histogram can be generated using any countable hardware event as the basis for the interrupt signal.

## Generating A PC Histogram
A PC histogram can be generated on any countable event by calling either of the following low-level functions:

### C:
```c
void *buf;
unsigned bufsiz;
vptr_t offset;
unsigned scale;
int EventSet = PAPI_NULL, EventCode, threshold, flags;
int retval = PAPI_profil(buf, bufsiz, offset, scale, EventSet, EventCode, threshold, flags);
```
Arguments for `PAPI_profil`:

* *buf* -- pointer to a buffer of bufsiz bytes in which the histogram counts are stored in an array of unsigned short, unsigned int, or unsigned long long values, or 'buckets'. 
* *bufsiz* -- the size of the histogram buffer in bytes.
* *offset* -- the start address of the region to be profiled.
* *scale* -- a contraction factor that indicates how much smaller the histogram buffer is than the region to be profiled.
* *EventSet* -- the PAPI EventSet to profile when it is started.
* *EventCode* -- code of the Event in the EventSet to profile.
* *threshold* -- minimum number of events that must occur before the PC is sampled. If hardware overflow is supported for your component, this threshold will trigger an interrupt when reached. 
* *flags* -- bit pattern to control profiling behavior.

```c
PAPI_sprofil_t *prof;
int profcnt, EventSet, EventCode, threshold, flags;
int retval = PAPI_sprofil(prof, profcnt, EventSet, EventCode, threshold, flags);
```
Arguments for `PAPI_sprofil`:

* **prof* -- pointer to an array of PAPI_sprofil_t structures. Each copy of the structure contains the following:
  * buf -- pointer to a buffer of bufsiz bytes in which the histogram counts are stored in an array of unsigned short, unsigned int, or unsigned long long values, or 'buckets'. The size of the buckets is determined by values in the flags argument.
  * bufsiz -- the size of the histogram buffer in bytes. It is computed from the length of the code region to be profiled, the size of the buckets, and the scale factor as discussed below.
  * offset -- the start address of the region to be profiled.
  * scale -- broadly and historically speaking, a contraction factor that indicates how much smaller the histogram buffer is than the region to be profiled. More precisely, scale is interpreted as an unsigned 16-bit fixed-point fraction with the decimal point implied on the left. Its value is the reciprocal of the number of addresses in a subdivision, per counter of histogram buffer.
* *profcnt* -- number of structures in the prof array for hardware profiling.
* *EventSet* -- the PAPI EventSet to profile when it is started.
* *EventCode* -- code of the Event in the EventSet to profile.
* *threshold* -- threshold value for the Event triggers the handler.
* *flags* -- bit pattern to control profiling behavior.

**Note: The profiling routines have no Fortran interface.**

<!---
### Arguments

* *buf* -- pointer to profile buffer array.
* *bufsiz* -- the size of the histogram buffer in bytes.
* *offset* -- the start address of the region to be profiled.
* *scale* -- scaling factor for bin values.
* *EventSet* -- The PAPI EventSet to profile when it is started.
* *EventCode* -- code of the Event in the EventSet to profile.
* *threshold* -- threshold value for the Event triggers the handler.
* *flags* -- bit pattern to control profiling behavior.
--->

The defined bit values for the flags variable are shown in the table below:

|Defined bit |Description|
|---|---|
|PAPI\_PROFIL\_POSIX |Default type of profiling.
|PAPI\_PROFIL\_RANDOM |Drop a random 25% of the samples.
|PAPI\_PROFIL\_WEIGHTED |Weight the samples by their value.
|PAPI\_PROFIL\_COMPRESS |Ignore samples if hash buckets get big.
|PAPI\_PROFIL\_BUCKET_16 |Save samples in 16-bit hash buckets. 
|PAPI\_PROFIL\_BUCKET_32 |Save samples in 32-bit hash buckets. 
|PAPI\_PROFIL\_BUCKET_64 |Save samples in 64-bit hash buckets. 
|PAPI\_PROFIL\_FORCE_SW |Force software overflow in profiling.
|PAPI\_PROFIL\_DATA_EAR |Use data address register profiling.
|PAPI\_PROFIL\_INST_EAR |Use instruction address register profiling.
|PAPI\_PROFIL\_BUCKETS |PAPI_PROFIL_BUCKET_16 or PAPI_PROFIL_BUCKET_32 or PAPI_PROFIL_BUCKET_64.


**PAPI\_profil** creates a histogram of overflow counts for a specified region of the application code by using its first four parameters to create the data structures needed by **PAPI\_sprofil** and then calls PAPI\_sprofil to do the work. PAPI\_sprofil assumes a pre-initialized PAPI\_sprofil\_t structure and enables profiling for the EventSet based on its value. Note that the EventSet must be in the stopped state in order for either call to succeed. More than one hardware event can be profiled at the same time by making multiple independent calls to these functions for the same EventSet before calling PAPI\_start. This can be useful for the simultaneous generation of profiles of two or more related events, for example L1 cache misses and L2 cache misses. Profiling can be turned off for specific events by calling the function for that event with a threshold of zero. On success, these functions return PAPI\_OK and on error, a non-zero error code is returned. For more code examples, see profile.c, profile\_twoevents.c or sprofile.c in the ctests directory of the PAPI source distribution.

For a more extensive description of the parameters in the PAPI\_profil call, see the [PAPI\_profil man page](https://icl.utk.edu/projectsdev/papi/docs/d9/d96/classPAPI__profil.html).

In the following code example, PAPI\_profil is used to generate a PC histogram:
```c
#include <papi.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

void handle_error (int retval)
{
    printf("PAPI error %d: %s\n", retval, PAPI_strerror(retval));
    exit(1);
}

int main()
{
    int retval;
    int EventSet = PAPI_NULL;
    unsigned long start, end, length;
    const PAPI_exe_info_t *prginfo = NULL;
    unsigned short *profbuf;
		
    /* Initialize the PAPI library */
    retval = PAPI_library_init(PAPI_VER_CURRENT);
    if (retval != PAPI_VER_CURRENT & retval > 0)
        handle_error(retval);

    /* Check for possible failures */	
    if (retval < 0)
	handle_error(retval);

    prginfo = PAPI_get_executable_info();
    if (prginfo == NULL)
	 handle_error(-1);
		
    start = (unsigned long)prginfo->address_info.text_start;
    end = (unsigned long)prginfo->address_info.text_end;
    length = end - start;
		
    profbuf = (unsigned short *)malloc(length*sizeof(unsigned short));
    if (profbuf == NULL)
        handle_error(-1);
		
    memset(profbuf,0x00,length*sizeof(unsigned short));

    retval = PAPI_create_eventset(&EventSet);
    if (retval != PAPI_OK)
        handle_error(retval);
		
    /* Add Total FP Instructions Executed to our EventSet */
    retval = PAPI_add_event(EventSet, PAPI_FP_INS);
    if (retval != PAPI_OK)
        handle_error(retval);

    /* Generate PC histogram */
    retval = PAPI_profil(profbuf, length, &start, 65536, EventSet, PAPI_FP_INS,
                         1000000, PAPI_PROFIL_POSIX | PAPI_PROFIL_BUCKET_16);
    if (retval != PAPI_OK)
	handle_error(retval);
		
    /* Start counting */
    retval = PAPI_start(EventSet);
    if (retval != PAPI_OK)
        handle_error(retval);

    /* Executes if all low-level PAPI
    function calls returned PAPI_OK */
    printf("\033[0;32mPASSED\n\033[0m");
    exit(0);  
}
```
### Output

    PASSED

On success, all PAPI functions return PAPI_OK and the above output is returned. On error, a non-zero error code is returned.