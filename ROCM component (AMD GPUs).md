# ROCM Component (Advanced Micro Devices GPU Support)

The ROCM component exposes numerous performance events on AMD GPUs.

On this page:

* [Enabling the ROCM Component](#markdown-header-enabling-the-rocm-component)

# Enabling the ROCM Component #

To enable reading ROCM events the user needs to link against a PAPI library that was configured with the ROCM component enabled. As an example the following command: `./configure --with-components="rocm"` is sufficient to enable the component.

Typically, the utility "papi_components_avail" (available in `papi/src/utils/papi_components_avail`) will display the components available to the user, and whether they are disabled,and when they are disabled why.