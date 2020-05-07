# Components (under construction)

* [Installation](#markdown-header-installation)
* [Overview](#markdown-header-overview)

***
## Installation

To install PAPI with additional components one has to specify them during configure.

For example, to install PAPI with the CUDA component enabled:

	./configure --with-components="cuda"
	
If multiple components are to be installed, they must be specified as a comma separated list.

Example:

	./configure --with-components="appio,coretemp,cuda"
	
***
## Overview

The following table list all available components.

**Note:** The name of the components in the table is given as it must be used in configure.
**Before installing a component, please read further instructions by clicking on the desired component name.**


Component Name | Description
:--- | :---
[appio](../src/master/src/components/appio/README) | determines I/O by intercepting I/O system calls on Linux
[bgpm]() | under construction
[coretemp]() | under construction
[coretemp_freebsd]() | under construction
[cuda]() | under construction
[emon]() | under construction
[example]() | under construction
[host_micpower]() | under construction
[infiniband]() | under construction
[io]() | under construction
[libmsr](../src/master/src/components/libmsr/README.md) | supports measuring and capping power usage on recent Intel architectures using the RAPL interface
[lmsensors]() | under construction
[lustre]() | under construction
[micpower]() | under construction
[mx]() | under construction
[net]() | under construction
[nvml]() | under construction
[pcp]() | under construction
[perf_event]() | under construction
[perf_event_uncore]() | under construction
[perfctr]() | under construction
[perfctr_ppc]() | under construction
[perfmon_ia64]() | under construction
[perfmon2]() | under construction
[powercap]() | under construction
[powercap_ppc]() | under construction
[rapl]() | under construction
[rocm](PAPI-Component-ROCM) | exposes numerous performance events on AMD GPUs
[rocm_smi]() | under construction
[sde]() | under construction
[sensors_ppc]() | under construction
[stealtime]() | under construction
[vmware]() | under construction

***

|   | Component Name | Description
|---|:---| :--- | :---
**CPU**| |
| |[perf_event]()| under construction
| |[perf_event_uncore]()| under construction
| |[perfctr]() | under construction
| |[perfctr_ppc]() | under construction
| |[perfmon_ia64]() | under construction
| |[perfmon2]() | under construction
**IO**| | 
| |[appio](../src/master/src/components/appio/README) | determines I/O by intercepting I/O system calls on Linux
| |[io]() | under construction
| |[lustre]() | under construction
**Network** | | 
| |[infiniband]() | under construction
| |[net]() | under construction
**Power** | |
| |[libmsr](../src/master/src/components/libmsr/README.md) | supports measuring and capping power usage on recent Intel architectures using the RAPL interface
| |[powercap]() | under construction
| |[powercap_ppc]() | under construction
| |[rapl]() | under construction
**Graphics Accelerator** | |
| |[cuda]() | under construction
| |[nvml]() | under construction
| |[rocm](PAPI-Component-ROCM) | exposes numerous performance events on AMD GPUs
| |[rocm_smi]() | under construction
**Other** | |
| |[bgpm]() | under construction
| |[coretemp]() | under construction
| |[coretemp_freebsd]() | under construction
| |[emon]() | under construction
| |[example]() | under construction
| |[host_micpower]() | under construction
| |[lmsensors]() | under construction
| |[micpower]() | under construction
| |[mx]() | under construction
| |[pcp]() | under construction
| |[sde]() | under construction
| |[sensors_ppc]() | under construction
| |[stealtime]() | under construction
| |[vmware]() | under construction