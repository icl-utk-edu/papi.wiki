# Supported Architectures


* AMD CPUs up to Zeppelin Zen --- power for Fam17h
* AMD GPUs Vega --- power, temperature, fan
* ARM Cortex A8, A9, A15, ARM64 --- ARM uncore-support
* CRAY: Gemini and Aries interconnects --- power/energy
* IBM Blue Gene Series --- Q: 5D-Torus, I/O system --- EMON power/energy
* IBM Power Series --- PCP for POWER9-nest
* Intel Sandy|Ivy Bridge, Haswell, Broadwell, Skylake, Kabylake, Cascadelake, KNC, KNL, KNM
* Intel RAPL (power/energy) --- power capping
* InfiniBand
* Lustre FS
* NVIDIA Tesla, Kepler, Maxwell, Pascal, Volta: support for multiple GPUs
* NVIDIA: support for NVLink
* NVIDIA NVML (power/energy) --- power capping


| Vendor | Architecture | Additional Support |
|--------|--------------|--------------------|
|**AMD** | Family 17h Zeppelin Zen | power monitoring |
|        | Family 16h Jaguar | |
|        | Family 15h   | |
|        | Family 14h   | |
|        | Family 12h   | |
|        | Family 11h   | |
|        | Family 10h   | |
|**AMD GPUs**| Vega     | power monitoring, temperature, fan |
|**ARM** | Cortex, Cavium ThunderX, ARM64 | uncore | |
|**Cray**| Gemini network | |
|        | Aries network | | 
|**IBM** | Power 9 | power monitoring (lmsensors) |
|        | Power 5, 6, 7, 8 |  |
|        | Blue Gene Q   | 5D-Torus, I/O system, EMON power/energy |
|        | Blue Gene L,P | |
|**Intel**| Skylake, Kabylake, Cascadelake | Power capping |
|        | Broadwell (H/DE/EP) | Power capping |
|        | Haswell (EP) | RAPL power/energy monitoring, Power capping |
|        | Ivy Bridge (EP) | RAPL power/energy monitoring |
|        | Sandy Bridge (EP) | RAPL power/energy monitoring |
|        | Nehalem, Nehalem-EX, Westmere, Westmere-EX | |
|        | Knights Mill | Power monitoring, capping |
|        | Knights Landing | Power monitoring, capping |
|        | Knights Corner | Power monitoring |
|**InfiniBand**| InfiniBand network | |
|**NVIDIA**| Tesla, Kepler, Maxwell, Pascal, Volta | support for multiple GPUs |
|        |   | support for NVLink | 
|        |   | Power monitoring, capping |