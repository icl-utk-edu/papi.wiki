# Overview 

The Performance Application Programming Interface (PAPI) provides tool designers and application engineers with a consistent interface and methodology for the use of low-level performance counter hardware found across the entire compute system (i.e. CPUs, GPUs, on/off-chip memory, interconnects, I/O system, energy/power, etc.). PAPI enable users to see, in near real time, the relations between software performance and hardware events across the entire computer system.

[The ECP Exa-PAPI project](https://icl.utk.edu/exa-papi/) builds on the latest PAPI project and extends it with:

* Performance counter monitoring capabilities for new and advanced ECP hardware, and software technologies.
* Fine-grained power management support.
* Functionality for performance counter analysis at "task granularity" for task-based runtime systems.
* "Software-defined Events" that originate from the ECP software stack and are currently treated as black boxes (i.e., communication libraries, math libraries, task-based runtime systems, etc.)

The objective is to enable monitoring of both types of performance events—hardware- and software-related events—in a uniform way, through one consistent PAPI interface. Third-party tools and application developers will have to handle only a single hook to PAPI in order to access all hardware performance counters in a system, including the new software-defined events.


## [Downloading and Installing PAPI](Downloading-and-Installing-PAPI.md)

## [PAPI 5.7.0 Release](PAPI-5.7.0-Release)

# PAPI Counter Interfaces

## [The NEW High-Level API](papi-hl.md)

The current (old) high-level API (Application Programming Interface) ([final release: 5.7.0](http://icl.utk.edu/papi/software/view.html?id=261)) will be replaced with a NEW high-level API (first release: 6.0.0 planned for Q4 2019). 

The new high-level API lets you record hardware events inside instrumented regions of serial, multi-processing (MPI, SHMEM) and thread (OpenMP, Pthreads) parallel applications. It is designed for simplicity, not flexibility. For more details , click [here](papi-hl.md) or on the title above.