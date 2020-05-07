# Components (under construction)

PAPI provides several components that allow to monitor system information of CPUs, network cards, graphics accelerator cards, parallel file systems and more.

For example, to install PAPI with the CUDA component enabled, one has to use the following configure option:

	./configure --with-components="cuda"
	
If multiple components are to be installed, they must be specified as a comma separated list.

Example:

	./configure --with-components="COMP1,COMP2,...,COMPN"
	
The following table list all available components.

Component Name | Description
--- | ---
[appio]() | under construction
[bgpm]() | under construction
[coretemp]() | under construction
[coretemp_freebsd]() | under construction
[cuda]() | under construction
[emon]() | under construction
[example]() | under construction
[host_micpower]() | under construction
[infiniband]() | under construction
[io]() | under construction
[libmsr]() | under construction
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
[rocm]() | under construction
[rocm_smi]() | under construction
[sde]() | under construction
[sensors_ppc]() | under construction
[stealtime]() | under construction
[vmware]() | under construction


**Note:** The name of the components in the table is given as it must be used in configure. Also, several components need more specifications such as a root directory of the component's library. **Before installing a component, please 
read further instructions by clicking on the desired component.**
	
