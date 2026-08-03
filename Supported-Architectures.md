# Table of Contents
1. [CPU Support](#cpu-support)
2. [APU/GPU Support](#apugpu-support)
    - [AMD](#amd)
    - [NVIDIA](#nvidia)
    - [Intel](#intel)
3. [AI Accelerator Support](#ai-accelerator-support)
4. [Network Support](#network-support)
5. [Power/Energy Support](#powerenergy-support)
6. [I/O Systems Support](#io-systems-support)

# CPU Support
|             | `perf_event`/`perf_event_uncore` | `topdown`|
|-------------|-------------| -------------|
| AMD CPUs | up-to Zen5 | <div align="center">:no_entry_sign:</div> | 
| ARM CPUs | up-to ARMv8, ARMv9 (including Cortex and Neoverse series) | <div align="center">:no_entry_sign:</div>  |
| IBM CPUs | up-to Power10 | <div align="center">:no_entry_sign:</div>  |
| Intel Non-hybrid CPUs | up-to Granite Rapids| up-to Granite Rapids |
| Intel Hybrid CPUs | up-to Raptor Lake| up-to Raptor Lake |


# APU/GPU Support
## AMD
|             | `rocm` | `rocm_smi` | `rocp_sdk` | `amd_smi` |
|-------------|-------------|-------------|-------------|-------------|
| AMD APUs | up-to CDNA3 | up-to CDNA3 | up-to CDNA3 | up-to CDNA3|
| AMD GPUs | up-to CDNA3 | up-to CDNA2 | up-to CDNA3 | up-to CDNA3 |

For further information on the `amd_smi` and `rocp_sdk` components please visit the GitHub Wiki pages [Hardware and Software Support - AMD_SMI Component](https://github.com/icl-utk-edu/papi/wiki/Hardware-and-Software-Support-%E2%80%90-AMD_SMI-Component) and [Hardware and Software Support - ROCP_SDK Component](https://github.com/icl-utk-edu/papi/wiki/Hardware-and-Software-Support-%E2%80%90-ROCP_SDK-Component) respectively.

## NVIDIA

|             | `cuda` |
|-------------|-------------|
| NVIDIA GPUs | up-to Blackwell |

For further information on the `cuda` component please visit the GitHub Wiki Page [Hardware and Software Support - Cuda Component](https://github.com/icl-utk-edu/papi/wiki/Hardware-and-Software-Support-%E2%80%90-Cuda-Component).

## Intel
|             | `intel_gpu` |
|-------------|-------------|
| Intel GPUs | up-to Xe2-HPG |

# AI Accelerator Support
|             | `gaudi2` |
|-------------|-------------|
| Intel Accelerators | up-to Gaudi2 |

# Network Support
|             | `cray_cassini` | `infiniband`|
|-------------|-------------| -------------|
| HPE Cray Interconnects | <div align="center">:white_check_mark:</div>  | <div align="center">:no_entry_sign:</div> | 
| Infiniband Interconnects | <div align="center">:no_entry_sign:</div>  | <div align="center">:white_check_mark:</div> |

The `cray_cassini` component was developed by HPE Cray; therefore, `cray_cassini` is not open source nor developed directly by the PAPI team. However, we list `cray_cassini` for completion.

# Power/Energy Support
|             | `rapl`| `nvml`|
|-------------|-------------| -------------|
| Intel Non-hybrid CPUs | up-to Granite Rapids | <div align="center">:no_entry_sign:</div> | 
| Intel Hybrid CPUs | up-to Raptor Lake | <div align="center">:no_entry_sign:</div> | 
| NVIDIA GPUs | <div align="center">:no_entry_sign:</div>  | up-to Blackwell |

# I/O Systems Support
|             | `lustre` |
|-------------|-------------|
| Lustre Filesystem | <div align="center">:white_check_mark:</div> |
