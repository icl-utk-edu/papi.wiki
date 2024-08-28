This page provides a general overview of the PAPI library with a discussion of all major features and functionality.

1. [Intended Audience](#intended-audience)
2. [C and Fortran Calling Interfaces](#c-and-fortran-calling-interfaces)
3. [Components](#components)
4. [Example Code](#example-code)
5. [Events](#events)
>* [Native Events](#native-events)
>* [Preset Events](#preset-events)
>* [Event Query](#event-query)
>* [Event Translation](#event-translation)
>* [Event Sets](#event-sets)
6. [Getting and Setting Options](#getting-and-setting-options)
7. [PAPI Counter Interfaces](#papi-counter-interfaces)
>* [High Level API](#high-level-api)
>* [Simplified Rate Functions](#simplified-rate-functions)
>* [Low Level API](#low-level-api)
8. [PAPI Timers](#papi-timers)
9. [PAPI System Information](#papi-system-information)
10. [Advanced PAPI Features](#advanced-papi-features)
>* [Multiplexing](#multiplexing)
>* [Parallel Programming](#parallel-programming)
>* [Overflow](#overflow)
>* [Statistical Profiling](#statistical-profiling)
11. [PAPI Error Handling](#papi-error-handling)
12. [PAPI Utilities](#papi-utilities)


***
# Intended Audience
Welcome to PAPI, the Performance API. This overview will provide you with a discussion of how to use the different components and functions of PAPI. The intended audience includes application developers, performance tool writers, and curious students of performance who wish to access performance data to tune and model application performance. You should have some level of familiarity with C and Fortran, and have a basic knowledge of computer architecture and programming. 

***
# C and Fortran Calling Interfaces
PAPI is written in C. The function calls in the C interface are defined in the header file, **papi.h** and consist of the following form:

	<returned data type> PAPI_function_name(arg1, arg2, …)
	
The function calls in the Fortran interface are defined in the source file, **papi_fwrappers.c** and consist of the following form:

 
	PAPIF_function_name(arg1, arg2, …, check) 
 
As you can see, the C function calls have equivalent Fortran function calls (PAPI\_<call\> becomes PAPIF\_<call\>). This is generally true for most function calls, except for the functions that return C pointers to structures, such as PAPI_get_opt and PAPI_get_executable_info, which are either not implemented in the Fortran interface, or implemented with different calling semantics. In the function calls of the Fortran interface, the return code of the corresponding C routine is returned in the argument, **check**.

For most architectures, the following relation holds between the pseudo-types listed and Fortran variable types:

|Pseudo-type|Fortran type|Description|
|---|---|---|
|C\_INT|INTEGER|Default Integer type|
|C\_FLOAT|REAL	|Default Real type|
|C\_LONG\_LONG|INTEGER*8|Extended size integer|
|C\_STRING|CHARACTER*(PAPI\_MAX\_STR\_LEN)|Fortran string|
|C\_INT FUNCTION|EXTERNAL INTEGER FUNCTION|Fortran function returning integer result|

Array arguments must be of sufficient size to hold the input/output from/to the subroutine for predictable behavior. The array length is indicated either by the accompanying argument or by internal PAPI definitions.

Subroutines accepting **C\_STRING** as an argument are on most implementations capable of reading the character string length as provided by Fortran. In these implementations, the string is truncated or space padded as necessary. For other implementations, the length of the character array is assumed to be of sufficient size. No character string longer than **PAPI\_MAX\_STR\_LEN** is returned by the PAPIF interface.


***
# Components

PAPI provides several components that allow you to monitor system information of CPUs, network cards, graphics accelerator cards, parallel file systems and more. While the CPU components, **perf\_event** and **perf\_event\_uncore**, and the **sysdetect** component are enabled by default, all other components have to be specified during the installation process. 

## Components Types

In PAPI there are two types of components: 

* *Standard*: fully initialized after a call to **PAPI\_library\_init** (e.g. **perf\_event** and **perf\_event\_uncore**);
* *Delay Init*: fully initialized after a call to any of the PAPI functions that access the component, like **PAPI\_enum\_cmp\_event** or **PAPI\_add\_event** (e.g. **cuda** and **rocm**).

After calling **PAPI_library_init**, *Delay Init* components are in an intermediate initialization state. This is conveyed to the user by setting the *disabled* flag of the component info structure to **PAPI_EDELAY_INIT**. If the user does not need to access the component info structure, the user does not need to be concerned with delayed initialization. *Delay Init* components initialization is completed by, e.g., a call to **PAPI_enum_cmp_event**. If the call returns **PAPI_OK** the component *disabled* flag is updated from **PAPI_EDELAY_INIT** to **PAPI_OK**.

The reason PAPI has *Delay Init* components is to minimize overhead. Some components, like GPU components, may have hundreds of thousands of events that require several minutes to be accessed. If a component with hundreds of thousands of events is configured in PAPI but the user does not need it, it would be unreasonable for the user to wait several minutes for the component to be initialized.
 
## Installation of Components

To install PAPI with additional components, you have to specify them during configure.

For example, to install PAPI with the CUDA component enabled:

	./configure --with-components="cuda"

For CUDA, PAPI requires one environment variable: `PAPI_CUDA_ROOT`. This is
required for both compiling and runtime. Typically in Linux one would export this (example is shown below) variable but
some systems have software to manage environment variables (such as `module` or
`spack`), so consult with your sysadmin if you have such management software. Eg:

    export PAPI_CUDA_ROOT=/path/to/installed/cuda

	
If you want to install multiple components, you must specify them as a space separated list.

Example:

	./configure --with-components="appio coretemp cuda nvml"
	
## List of Components
The following table list all available components.

**Before installing a component, please read further instructions by clicking on the desired component name.**

**Note:** The name of the components in the table is shown as it must be used in configure.


|   | Component Name | Description
|---|:---| :---
**CPU**| |
| |[perf_event](https://github.com/icl-utk-edu/papi/blob/master/src/components/perf_event/README.md)| Linux perf_event CPU counters (default)
| |[perf_event_uncore](https://github.com/icl-utk-edu/papi/blob/master/src/components/perf_event_uncore/README.md)| Linux perf_event CPU uncore and northbridge (default)
| |perfctr | Linux perfctr CPU counters (only used for Linux before 2.6.31.)
| |perfctr_ppc | Linux perfctr CPU counters for IBM PowerPC (9) architecture (only used for Linux before 2.6.31.)
| |perfmon_ia64 | Linux perfmon2 CPU counters for Itanium architecture (only used for Linux before 2.6.31.)
| |perfmon2 | Linux perfmon2 CPU counters (only used for Linux before 2.6.31.)
**GPU** | |
| |[cuda](https://github.com/icl-utk-edu/papi/blob/master/src/components/cuda/README.md) | CUDA events and metrics via NVIDIA CuPTI interfaces
| |[nvml](https://github.com/icl-utk-edu/papi/blob/master/src/components/nvml/README.md) | NVIDIA hardware counters (usage, power, temperature, fan speed, etc)
| |[rocm](https://github.com/icl-utk-edu/papi/blob/master/src/components/rocm/README.md) | GPU events and metrics via AMD ROCm-PL API
| |[rocm_smi](https://github.com/icl-utk-edu/papi/blob/master/src/components/rocm_smi/README.md) | AMD GPU hardware counters (usage, power, temperature, fan speed, etc)
| |[intel_gpu](https://github.com/icl-utk-edu/papi/blob/master/src/components/intel_gpu/README.md) | Intel GPU hardware performance metrics through Intel oneAPI Level Zero Interface
**Power** | |
| |[host_micpower](https://github.com/icl-utk-edu/papi/blob/master/src/components/host_micpower/README.md) | Host-side power usage on MIC guest cards
| |[libmsr](https://github.com/icl-utk-edu/papi/blob/master/src/components/libmsr/README.md) | Measuring and capping power usage on recent Intel architectures using the RAPL interface
| |[micpower](https://github.com/icl-utk-edu/papi/blob/master/src/components/micpower/README.md) | Power usage on Intel Xeon Phi (MIC)
| |[nvml](https://github.com/icl-utk-edu/papi/blob/master/src/components/nvml/README.md) | NVIDIA hardware counters (usage, power, temperature, fan speed, etc)
| |[powercap](https://github.com/icl-utk-edu/papi/blob/master/src/components/powercap/README.md) | Linux powercap energy measurements
| |[powercap_ppc](https://github.com/icl-utk-edu/papi/blob/master/src/components/powercap_ppc/README.md) | Linux powercap energy measurements for IBM PowerPC (9) architecture
| |[rapl](https://github.com/icl-utk-edu/papi/blob/master/src/components/rapl/README.md) | Linux RAPL energy measurements
| |[rocm_smi](https://github.com/icl-utk-edu/papi/blob/master/src/components/rocm_smi/README.md) | AMD GPU hardware counters (usage, power, temperature, fan speed, etc)
| |[sensors_ppc](https://github.com/icl-utk-edu/papi/blob/master/src/components/sensors_ppc/README.md) | Linux sensors_ppc energy measurements
**Network** | | 
| |[infiniband](https://github.com/icl-utk-edu/papi/blob/master/src/components/infiniband/README.md) | Linux Infiniband statistics using the sysfs interface
| |[net](https://github.com/icl-utk-edu/papi/blob/master/src/components/net/README.md) | Linux network driver statistics
**I/O**| | 
| |[appio](https://github.com/icl-utk-edu/papi/blob/master/src/components/appio/README.md) | Linux I/O system calls 
| |[io](https://github.com/icl-utk-edu/papi/blob/master/src/components/io/README.md) | Linux I/O statistics from /proc/self/io
| |[lustre](https://github.com/icl-utk-edu/papi/blob/master/src/components/lustre/README.md) | Lustre filesystem statistics
| |[stealtime](https://github.com/icl-utk-edu/papi/blob/master/src/components/stealtime/README.md) | Stealtime filesystem statistics
**Other** | |
| |[bgpm](https://github.com/icl-utk-edu/papi/blob/master/src/components/bgpm/README.md) | Hardware counters for Blue Gene/Q
| |[coretemp](https://github.com/icl-utk-edu/papi/blob/master/src/components/coretemp/README.md) | Linux hwmon temperature and other info
| |[coretemp_freebsd](https://github.com/icl-utk-edu/papi/blob/master/src/components/coretemp_freebsd/README.md) | FreeBSD hwmon temperature and other info
| |[emon](https://github.com/icl-utk-edu/papi/blob/master/src/components/emon/README.md) | EMON counters for Blue Gene/Q
| |[example](https://github.com/icl-utk-edu/papi/blob/master/src/components/example/README.md) | Simple example component
| |[lmsensors](https://github.com/icl-utk-edu/papi/blob/master/src/components/lmsensors/README.md) | Linux LMsensor statistics
| |[mx](https://github.com/icl-utk-edu/papi/blob/master/src/components/mx/README.md) | Myricom MX (Myrinet Express) statistics
| |[pcp](https://github.com/icl-utk-edu/papi/blob/master/src/components/pcp/README.md) | Performance Co-Pilot
| |[sde](https://github.com/icl-utk-edu/papi/blob/master/src/components/sde/README.md) | Software defined events
| |[vmware](https://github.com/icl-utk-edu/papi/blob/master/src/components/vmware/README.md) | Support for VMware (vmguest and pseudo counters)
| |[sysdetect](https://github.com/icl-utk-edu/papi/blob/master/src/components/sysdetect/README.md) | Support for system detection information

***
# Example Code

* [Low Level Functions Code Example](https://github.com/icl-utk-edu/papi/wiki/PAPI-LL)
* [High Level Functions Code Example](https://github.com/icl-utk-edu/papi/wiki/PAPI-HL)

Throughout this overview are a number of blocks of example code. It is our intention that this code will be executable by simply copying it into a file, compiling it, and linking it to the PAPI library. Many code blocks will reference a error handling function called handle_error(). The version of handle_error() that is implemented in example code blocks can be seen below:

	#include <papi.h> 
	#include <stdio.h>
	#include <stdlib.h>
	
	void handle_error (int retval)
	{
	     printf("PAPI error %d: %s\n", retval, PAPI_strerror(retval));
	     exit(1);
	}

As a note, you can create your own handle_error() functionv if you would like. Another variation of handle_error() can be seen in the section titled [Handling Errors](https://github.com/icl-utk-edu/papi/wiki/PAPI-Error-Handling#handling-errors) of PAPI Error Handling. 

<!---
We have developed and tested these examples assuming a linux and gcc toolchain. Your environment may differ and require appropriate adaptation. To compile the above error handler, assuming that the file containing it is in the same directory as papi.h, use a command line similar to:

	gcc -I. -c handle_error.c
--->

To compile an example code block, use a command such as the one below:

	gcc -I. example.c libpapi.a -o example

If you encounter example code that will not compile and run, please let us know. Keeping our examples up to date is an ongoing process.

***
# [Events](https://github.com/icl-utk-edu/papi/wiki/PAPI-Events)
PAPI counts events that occur on a cpu or other subsystem. There are usually more events to be measured than counter registers to count them in, so PAPI also provides the means to map events to counters. To learn more about events, click [here](https://github.com/icl-utk-edu/papi/wiki/PAPI-Events), or on the title above.

In addition to the events that are native to each component, PAPI defines a set of preset events that are standardized across all cpu components. To facilitate the discovery of supported events, PAPI provides query functions to inquire about the availability of specified events. Events are often referred to by name, but internally PAPI uses an opaque code to specify an event. Translation functions are provided to convert between names and codes. For convenience, event codes for a specific component can be collected into event sets. A variety of functions are available to manage event sets. Additionally, a number of options can be set, either for the behavior of the whole library, or for an individual event set.

All of these features are described in greater detail below.

## [Native Events](https://github.com/icl-utk-edu/papi/wiki/PAPI-Events#native-events)
Native events comprise the set of all events that are available for a specific component. For cpus, there are generally far more native events available than can be mapped onto PAPI preset events. For other components, native events are generally the only option available. Click [here](https://github.com/icl-utk-edu/papi/wiki/PAPI-Events#native-events), or on the title above for more information on native events and examples of their use.

## [Preset Events](https://github.com/icl-utk-edu/papi/wiki/PAPI-Events#preset-events)
Preset events, also known as predefined events, are a common set of cpu events deemed relevant and useful for application performance tuning. PAPI defines a set of about 100 preset events for cpus. A given cpu will implement a subset of those, often no more than several dozen. Although the names and calling semantics of preset events are standardized across platforms, the exact definitions are determined by the underlying hardware. Caveat emptor. For more details on preset events and examples of their use, click [here](https://github.com/icl-utk-edu/papi/wiki/PAPI-Events#preset-events), or on the title above.

## [Event Query](https://github.com/icl-utk-edu/papi/wiki/PAPI-Events#event-query)
Several low-level functions can be called to learn more about preset or native events.

**PAPI\_query\_event** returns `PAPI_OK` if the event can be counted or if the event cannot be counted an error code is returned. 

**PAPI\_get\_event\_info** returns a structure containing information about a specific event; and

**PAPI\_enum\_event** returns the next event in a sequence given the event code of a specific event. This function is useful for enumerating over a list of events.

For more details on these functions and examples of their use, click [here](https://github.com/icl-utk-edu/papi/wiki/PAPI-Events#event-query), or on the title above.

## [Event Translation](https://github.com/icl-utk-edu/papi/wiki/PAPI-Events#event-translation)
A preset or native event can be referenced by name or by event code. Most PAPI functions require an event code, while most user input and output is in terms of names. Two low-level functions are provided to translate between these formats. They are discussed with usage examples [here](https://github.com/icl-utk-edu/papi/wiki/PAPI-Events#event-translation) or by clicking on the title above.

## [Event Sets](https://github.com/icl-utk-edu/papi/wiki/PAPI-EventSets)
Event Sets are user-defined collections of hardware events (preset or native), which are measured together to provide meaningful information. Events in an Event Set must all belong to a single component. Multiple Event Sets can be defined at the same time, but only one per component can be active. For details on managing Event Sets, including function calls and example code, click [here](https://github.com/icl-utk-edu/papi/wiki/PAPI-EventSets) or on the title above.

## [Getting and Setting Options](https://github.com/icl-utk-edu/papi/wiki/PAPI-Options)
There are a number of options that can globally affect the operation of the entire PAPI library or locally affect a specific event set. These options can be reviewed and set by calling a pair of low-level functions, as described in more detail [here](https://github.com/icl-utk-edu/papi/wiki/PAPI-Options) and via the title above.

***
# PAPI Counter Interfaces
## [High Level API](https://github.com/icl-utk-edu/papi/wiki/PAPI-HL)
The high-level API (Application Programming Interface) provides the ability to record performance events inside instrumented regions of serial, multi-processing (MPI, SHMEM) and thread (OpenMP, Pthreads) parallel applications. It is designed for simplicity, not flexibility. For more details click [here](https://github.com/icl-utk-edu/papi/wiki/PAPI-HL) or on the title above.

## [Simplified Rate Functions](https://github.com/icl-utk-edu/papi/wiki/PAPI-Rates)
PAPI provides four simplified functions to get **Mflops/s** (floating point operation rate), **Mflips/s** (floating point instruction rate), **IPC** (instructions per cycle), and **EPC** (arbitrary events per cycle). For more details click [here](https://github.com/icl-utk-edu/papi/wiki/PAPI-Rates) or on the title above.

## [Low Level API](https://github.com/icl-utk-edu/papi/wiki/PAPI-LL)
The low-level API (Application Programming Interface) manages hardware events in user-defined groups called Event Sets. It is meant for experienced application programmers and tool developers wanting fine-grained measurement and control of the PAPI interface. It provides access to both PAPI preset and native events, and supports all installed components. For more details on the Low Level API, [click](https://github.com/icl-utk-edu/papi/wiki/PAPI-LL) here or on the title above.

***
# [PAPI Timers](https://github.com/icl-utk-edu/papi/wiki/PAPI-Timers)
PAPI provides four functions to measure time in microseconds or cycles for either real (wall clock) time or virtual (process) time. These timers use the most accurate timers available on the platform in use. More information on these routines can be found [here](https://github.com/icl-utk-edu/papi/wiki/PAPI-Timers) or by clicking the title above.

***
# [PAPI System Information](https://github.com/icl-utk-edu/papi/wiki/PAPI-System-Information)
This section explains the PAPI functions associated with obtaining hardware and executable information. Code examples along with the corresponding output are included as well.

***
# Advanced PAPI Features
PAPI supports a number of advanced features beyond simple event counting. You can learn more about these advanced topics by following the title links below.

## [Multiplexing](https://github.com/icl-utk-edu/papi/wiki/PAPI-Multiplexing)
Hardware Performance Counters are generally a scarce resource. There are often many more events of interest than counters to count them on. Multiplexing is one way around this dilemma. It doesn't come without trade-offs. Click [here](https://github.com/icl-utk-edu/papi/wiki/PAPI-Multiplexing) or the title above to learn more.

## [Parallel Programming](https://github.com/icl-utk-edu/papi/wiki/PAPI-Parallel-Programs)
PAPI can be used with parallel as well as serial programs. For a discussion of issues that come up in threaded or multiprocess environments, click [here](https://github.com/icl-utk-edu/papi/wiki/PAPI-Parallel-Programs) or the title above.

## [Overflow](https://github.com/icl-utk-edu/papi/wiki/PAPI-Overflow)
Most processors can generate an interrupt when a performance counter exceeds a threshold value. PAPI allows you to attach an interrupt handler to that occurrence so you can perform periodic activities where the period is determined by an event other than time. Learn more by clicking [here](https://github.com/icl-utk-edu/papi/wiki/PAPI-Overflow) or the title above.

## [Statistical Profiling](https://github.com/icl-utk-edu/papi/wiki/PAPI-Statistical-Profiling)
By using the overflow capabilities of PAPI, it is possible to create profiles of the distribution of various performance events across a selected address space. Learn more by clicking [here](https://github.com/icl-utk-edu/papi/wiki/PAPI-Statistical-Profiling) or on the title above.

***
# [PAPI Error Handling](https://github.com/icl-utk-edu/papi/wiki/PAPI-Error-Handling)
Sometimes things don't go as planned. Most PAPI routines will tell you when that happens. It's always a good idea to check if things worked and let someone know if they didn't. To learn more about the return codes that PAPI provides, and how to turn them into meaningful messages, click [here](https://github.com/icl-utk-edu/papi/wiki/PAPI-Error-Handling) or the title above.

Many of the code snippets in this Overview and in the PAPI man pages refer to a routine called handle_error. One possible implementation of this routine is shown [here](#example-code).

***
# PAPI Utilities
A collection of simple utility commands is available in the src/utils directory. See individual utilities for details on usage.

|Utility Name|	Description|
|---|---|
|[papi\_avail](http://icl.cs.utk.edu/projectsdev/papi/docs/d1/d28/papi_avail.html)|	provides availability and detail information for PAPI preset events
|[papi\_clockres](http://icl.cs.utk.edu/projectsdev/papi/docs/d7/d6e/papi_clockres.html)|	prints clock latency and resolution
|[papi\_cost](http://icl.cs.utk.edu/projectsdev/papi/docs/d1/d2b/papi_cost.html)|	provides costs of execution for PAPI start/stop, read and accum
|[papi\_command_line](http://icl.cs.utk.edu/projectsdev/papi/docs/d5/dab/papi_command_line.html)|	executes PAPI preset or native events from the command line
|[papi\_decode](http://icl.cs.utk.edu/projectsdev/papi/docs/df/dba/papi_decode.html)|	decodes PAPI preset events into a csv format suitable for PAPI\_encode\_events
|[papi\_event\_chooser](http://icl.cs.utk.edu/projectsdev/papi/docs/d3/db8/papi_event_chooser.html)|	given a list of named events, lists other events that can be counted with them
|[papi\_mem\_info](http://icl.cs.utk.edu/projectsdev/papi/docs/d5/d2d/papi_mem_info.html)|	provides information on the memory architecture of the current processor
|[papi\_native\_avail](http://icl.cs.utk.edu/projectsdev/papi/docs/d5/dfb/papi_native_avail.html)|	provides detailed information for PAPI native events