# The High-Level API

The current (old) high-level API (**A**pplication **P**rogramming **I**nterface) ([final release: 5.7.0](http://icl.utk.edu/papi/software/view.html?id=261)) will be replaced with a NEW high-level API (first release: 6.0.0 planned for Q4 2019). 

The new high-level API (**A**pplication **P**rogramming **I**nterface) provides the ability to record hardware events inside instrumented regions of serial, multi-processing (MPI, SHMEM) and thread (OpenMP, Pthreads) parallel applications. It is intended for users who want to perform simple event measurements in a very convenient way as they only have to mark code sections. **Events to be recorded are determined via an environment variable (PAPI_EVENTS)** that lists comma separated events for any component (see example below). This enables users to perform different measurements without recompiling. In addition, users do not need to take care of printing hardware events since an output is generated at the end of each measurement.

Some of the benefits of using the high-level API rather than the low-level API are that it is easier to use and requires less setup. For instance, the dynamic setting of hardware events via the environment variable and the automatic detection of components makes the use of the high-level API extremely simple.

It should also be noted that **the new high-level API can be used in conjunction with the low-level API** and, in fact, does call the low-level API.

The three functions of the new high-level API are listed in the table below. They allow users to record and print specific hardware events from both C and Fortran.

Function name                                          | Description
------------------------------------------------------ | ----------------------------------------------
[**PAPI\_hl\_region_begin**]() (const char \*region)   | begin a new region for reading hardware events
[**PAPI\_hl\_read**]() (const char \*region)           | read hardware events inside a region
[**PAPI\_hl\_region_end**]() (const char \*region)     | end region and store difference of hardware events

# Recording Hardware Events
The following code example shows the use of the high-level API by marking a code section.
### C:
```c
#include "papi.h"
	
int main()
{
	int retval;
			
	retval = PAPI_hl_region_begin("computation");
	if ( retval != PAPI_OK )
		handle_error(1);
		
	/* Do some computation here */
		
	retval = PAPI_hl_region_end("computation");
	if ( retval != PAPI_OK )
		handle_error(1);
}
```    

### Fortran:
```fortran
#include "fpapi.h"

      program main
      integer retval

      call PAPIf_hl_region_begin("computation", retval)
      if ( retval .NE. PAPI_OK ) then
         write (*,*) "PAPIf_hl_region_begin failed!"
      end if

      !do some computation here

      call PAPIf_hl_region_end("computation", retval)
      if ( retval .NE. PAPI_OK ) then
         write (*,*) "PAPIf_hl_region_end failed!"
      end if
      
      end program main
```
**Note:** To get a more detailed performance events evaluation **PAPI\_hl\_read** can be called several times inside a region. However, the name argument must match the corresponding region name.
    
#### Measurement Run:
If events are not specified via the environment variable **PAPI_EVENTS**, an output with default events is generated after the run.
If supported by the respective machine the following default events are recorded:

* perf::TASK-CLOCK
* PAPI\_TOT\_INS
* PAPI\_TOT\_CYC
* PAPI\_FP\_INS
* PAPI\_FP\_OPS

**Note:** Default events that are not available on the current machine, e.g. PAPI\_FP\_OPS, are automatically skipped.
If **PAPI_EVENTS** is set, the default events are not recorded (unless they are added to **PAPI_EVENTS**).
If some of the specified events cannot be interpreted, only the correct ones are taken for the measurement.

Set environment variable **PAPI_VERBOSE=1** to get more information.

The output is generated in the current directory by default. However, it is recommended to specify an output directory for larger measurements, especially for MPI applications via environment variable  **PAPI\_OUTPUT\_DIRECTORY**.

Example for setting hardware events and output directory:

```bash
export PAPI_EVENTS="PAPI_TOT_INS,PAPI_TOT_CYC"
export PAPI_OUTPUT_DIRECTORY=$scratch/measurement
```

This will generate a directory called "papi" in "$scratch/measurement" that contains one or more output files in case of a MPI application.

**Note:** Hardware events are stored as delta values, meaning the difference of the value from the end region call and the begin region call. Some events, like temperature or power, are specified as instantaneous values (see example below). In this case, only the value of the end region call is stored.

Example for setting instantaneous events:

```bash
export PAPI_EVENTS="coretemp:::hwmon0:temp2_input=instant"
```

#### Possible output file for a serial application:
```bash
cat papi/rank_Y8wOaM 
CPU in MHz:1994
Thread,JSON{Region:{Event:Value,...},...}
140306573408448,{"computation":{"REGION_COUNT":"4","CYCLES":"803553532","PAPI_TOT_INS":"800005802","PAPI_TOT_CYC":"800319604"}}
```
**Note:** The output example above shows hardware events for the region "computation". As it is a serial application there is only one thread containing hardware events. In case of a thread parallel application there would be a line for each thread. MPI applications would be saved in multiple files, one per MPI rank. In case more measurements are performed, the high-level library will not overwrite or delete old measurement directories. Instead, a timestamp is added to the old directory.

#### Human-Readable Output:

The generated measurement directory (see example above) can be converted in a better readable output via python. The python script **papi\_hl\_output\_writer.py** generates a JSON output file that contains all threads and MPI ranks of the measurement as well as derived metrics like IPC and others.

Example to generate a JSON output:

```bash
python papi_hl_output_writer.py --source=papi --type=accumulated
{
    "computation": {
        "Region count": 4,
        "Real time in s": 0.4,
        "IPC": 1.0,
        "Number of ranks": 1,
        "Number of threads": 1,
        "Number of processes": 1
    }
}
```
**Note:** The JSON output example above has been generated with the type option "accumulated" which summarizes performance events over all threads and MPI ranks. Use "**papi\_hl\_output\_writer.py --help**" to see all available options.


# The Advanced High-Level API

The following four functions of the new high-level API are optional and allow the user to control initialization and finalization as well as determine PAPI events and trigger output generation from both C and Fortran. 

Function name                                          | Description
-------------------------------------------------------| ----------------------------------------------
[**PAPI\_hl\_init**]() ()                              | initialize high-level library
[**PAPI\_hl\_finalize**]() ()                          | shutdown eventsets and clear up everything
[**PAPI\_hl\_set_events**]() (const char \*events)     | set specific events to be recorded
[**PAPI\_hl\_print_output**]() ()                      | generate output

The following code example shows the use of the advanced high-level API.
### C:
```c
#include "papi.h"
	
int main()
{
	int retval;
	
	retval = PAPI_hl_init();
	if ( retval != PAPI_OK )
		handle_error(1);
		
	retval = PAPI_hl_set_events("perf::TASK-CLOCK, PAPI_TOT_INS");
	if ( retval != PAPI_OK )
		handle_error(1);

			
	retval = PAPI_hl_region_begin("computation");
	if ( retval != PAPI_OK )
		handle_error(1);
		
	/* Do some computation here */
	
	retval = PAPI_hl_read("computation");
	if ( retval != PAPI_OK )
		handle_error(1);
	
	/* Do some computation here */
		
	retval = PAPI_hl_region_end("computation");
	if ( retval != PAPI_OK )
		handle_error(1);
		
	PAPI_hl_print_output();
	
	retval = PAPI_hl_finalize();
	if ( retval != PAPI_OK )
		handle_error(1);
}
```    

### Fortran:
```fortran
#include "fpapi.h"

      program main
      integer retval
      
      call PAPIf_hl_init(retval)
      if ( retval .NE. PAPI_OK ) then
         write (*,*) "PAPIf_hl_init failed!"
      end if
      
      call PAPIf_hl_set_events("perf::TASK-CLOCK,PAPI_TOT_INS", retval)
      if ( retval .NE. PAPI_OK ) then
         write (*,*) "PAPIf_hl_set_events failed!"
      end if

      call PAPIf_hl_region_begin("computation", retval)
      if ( retval .NE. PAPI_OK ) then
         write (*,*) "PAPIf_hl_region_begin failed!"
      end if

      !do some computation here
      
      call PAPIf_hl_read("computation", retval)
      if ( retval .NE. PAPI_OK ) then
         write (*,*) "PAPIf_hl_read failed!"
      end if
      
      !do some computation here

      call PAPIf_hl_region_end("computation", retval)
      if ( retval .NE. PAPI_OK ) then
         write (*,*) "PAPIf_hl_region_end failed!"
      end if
      
      call PAPIf_hl_print_output()

      call PAPIf_hl_finalize(retval)
      if ( retval .NE. PAPI_OK ) then
         write (*,*) "PAPIf_hl_finalize failed!"
      end if
      
      end program main
```