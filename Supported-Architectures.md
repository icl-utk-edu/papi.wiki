# Table of Contents
1. [CPU Performance Monitoring](#cpu-performance-monitoring)
2. [APU/GPU Performance Monitoring](#apugpu-performance-monitoring)
    - [AMD](#amd)
    - [NVIDIA](#nvidia)
    - [Intel](#intel)
3. [AI Accelerator Performance Monitoring](#ai-accelerator-performance-monitoring)
4. [Network Monitoring](#network-monitoring)
5. [Power and Energy Monitoring](#power-and-energy-monitoring)
6. [I/O Monitoring](#io-monitoring)

# CPU Performance Monitoring
<table>
  <tr>
    <th>PAPI Component</th>
    <th>Supported Architectures</th>
    <th>Latest Validated Generation</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td rowspan="5"><code>perf_event</code>/<code>perf_event_uncore</code></td>
    <td>AMD CPUs</td>
    <td>Zen 5</td>
    <td rowspan="5">Hardware performance counters</td>
  </tr>
  <tr>
    <td>ARM CPUs</td>
    <td>ARMv8 and ARMv9, including Cortex and Neoverse</td>
  </tr>
  <tr>
    <td>IBM CPUs</td>
    <td>POWER10</td>
  </tr>
  <tr>
    <td>Intel non-hybrid CPUs</td>
    <td>Granite Rapids</td>
  </tr>
  <tr>
    <td>Intel hybrid CPUs</td>
    <td>Raptor Lake</td>
  </tr>
  <tr>
    <td rowspan="2"><code>topdown</code></td>
    <td>Intel non-hybrid CPUs</td>
    <td>Granite Rapids</td>
    <td rowspan="2">Intel Top-Down microarchitecture analysis</td>
  </tr>
  <tr>
    <td>Intel hybrid CPUs</td>
    <td>Raptor Lake</td>
  </tr>
<table>

# APU/GPU Performance Monitoring
## AMD
<table>
  <tr>
    <th>PAPI Component</th>
    <th>Supported APU Architectures</th>
    <th>Supported GPU Architectures</th>
    <th>Latest Validated APU</th>
    <th>Latest Validated GPU</th>
    <th>Component Specific Compatibility Details</th>
  </tr>
  <tr>
    <td><code>amd_smi</code></td>
    <td>CDNA3</td>
    <td>CDNA3</td>
    <td>MI300A</td>
    <td>MI325X</td>
    <td><a href="https://github.com/icl-utk-edu/papi/wiki/Hardware-and-Software-Support-%E2%80%90-AMD_SMI-Component">Hardware and Software Support - AMD_SMI Component</a></td>
  </tr>
  <tr>
    <td><code>rocm</code></td>
    <td>CDNA3</td>
    <td>CDNA3</td>
    <td>MI300A</td>
    <td>MI325X</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td><code>rocm_smi</code></td>
    <td>CDNA3</td>
    <td>CDNA2</td>
    <td>MI300A</td>
    <td>MI250X</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td><code>rocp_sdk</code></td>
    <td>CDNA3</td>
    <td>CDNA3</td>
    <td>MI300A</td>
    <td>MI325X</td>
    <td><a href="https://github.com/icl-utk-edu/papi/wiki/Hardware-and-Software-Support-%E2%80%90-ROCP_SDK-Component">Hardware and Software Support - ROCP_SDK Component</a></td>
  </tr>
<table>

## NVIDIA
<table>
  <tr>
    <th>PAPI Component</th>
    <th>Supported Architectures</th>
    <th>Latest Validated GPU</th>
    <th>Component Specific Compatibility Details</th>
  </tr>
  <tr>
    <td><code>cuda</code></td>
    <td>Blackwell</td>
    <td>RTX Pro 6000</td>
    <td><a href="https://github.com/icl-utk-edu/papi/wiki/Hardware-and-Software-Support-%E2%80%90-Cuda-Component">Hardware and Software Support - Cuda Component</a></td>
  </tr>
<table>

## Intel
<table>
  <tr>
    <th>PAPI Component</th>
    <th>Supported Architectures</th>
    <th>Latest Validated GPU</th>
  </tr>
  <tr>
    <td><code>intel_gpu</code></td>
    <td>Xe2-HPG</td>
    <td>Arc B580</td>
  </tr>
<table>

# AI Accelerator Performance Monitoring
<table>
  <tr>
    <th>PAPI Component</th>
    <th>Supported Architectures</th>
    <th>Latest Validated Generation</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td><code>gaudi2</code></td>
    <td>Intel Gaudi2</td>
    <td>Gaudi2</td>
    <td>Hardware performance counters through the SPMU interface</td>
  </tr>
<table>

# Network Monitoring
<table>
  <tr>
    <th>PAPI Component</th>
    <th>Supported Interconnects</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td><code>cray_cassini</code></td>
    <td>HPE Cray Slingshot/Cassini interconnects</td>
    <td>Developed and distributed by HPE Cray</td>
  </tr>
  <tr>
    <td><code>infiniband</code></td>
    <td>InfiniBand interconnects</td>
    <td>InfiniBand monitoring support</td>
  </tr>
<table>

# Power and Energy Monitoring
<table>
  <tr>
    <th>PAPI Component</th>
    <th>Supported Hardware</th>
    <th>Latest Validated Generation</th>
  </tr>
  <tr>
    <td rowspan="2"><code>rapl</code></td>
    <td>Intel non-hybrid CPUs</td>
    <td>Granite Rapids</td>
  </tr>
  <tr>
    <td>Intel hybrid CPUs</td>
    <td>Raptor Lake</td>
  </tr>
  <tr>
    <td><code>nvml</code></td>
    <td>NVIDIA GPUs</td>
    <td>Blackwell</td>
<table>

# I/O Monitoring
<table>
  <tr>
    <th>PAPI Component</th>
    <th>Supported I/O</th>
  </tr>
  <tr>
    <td><code>lustre</code></td>
    <td>Lustre filesystem</td>
  </tr>
<table>