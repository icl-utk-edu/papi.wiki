# Supported Architectures


| Vendor | Hardware counter (core, uncore) | Additional Support |
|--------|--------------|--------------------|
|**AMD** | Family 17h Zeppelin Zen | Power monitoring |
|        | Family 16h Jaguar | |
|        | Family 15h   | |
|        | Family 14h   | |
|        | Family 12h   | |
|        | Family 11h   | |
|        | Family 10h   | |
|        | Opteron      | |
|        | Athlon       | |
|**AMD GPUs** <br><nobr>([More details - amd_smi component](https://github.com/icl-utk-edu/papi/wiki/Hardware-and-Software-Support-%E2%80%90-AMD_SMI-Component))</nobr> <br> ([More details - rocp_sdk component](https://github.com/icl-utk-edu/papi/wiki/Hardware-and-Software-Support-%E2%80%90-ROCP_SDK-Component))| Vega     | power monitoring, temperature, fan |
|**ARM** | Cortex, Cavium ThunderX, ARM64 | uncore | |
|**Cray**| Gemini network | |
|        | Aries network | | 
|**IBM** | Power 9 | "NEST" event support via PCP, Power monitoring (lmsensors) |
|        | Power 5, 6, 7, 8 |  |
|        | Blue Gene Q   | 5D-Torus, I/O system, EMON power monitoring |
|        | Blue Gene L,P | |
|**Intel**| Cascadelake | Power monitoring and capping |
|        | Kabylake  | Power monitoring and capping |
|        | Skylake | Power monitoring and capping |
|        | Broadwell (H/DE/EP) | Power monitoring and capping |
|        | Haswell (EP) | Power monitoring and capping |
|        | Ivy Bridge (EP) | Power monitoring |
|        | Sandy Bridge (EP) | Power monitoring |
|        | Nehalem, Nehalem-EX, Westmere, Westmere-EX | |
|        | Knights Mill | Power monitoring and capping |
|        | Knights Landing | Power monitoring and capping |
|        | Knights Corner | Power monitoring |
|**InfiniBand**| InfiniBand network | |
|**NVIDIA** <br> ([More details - cuda component](https://github.com/icl-utk-edu/papi/wiki/Hardware-and-Software-Support-%E2%80%90-Cuda-Component))| Volta | NVLink, Power monitoring and capping |
|        | Pascal | NVLink, Power monitoring |
|        | Maxwell | Power monitoring |
|        | Kepler | Power monitoring |
|        | Tesla | |