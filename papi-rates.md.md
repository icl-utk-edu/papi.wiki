# Simplified Papi functions for event rates

The following functions allow users to obtain event rates. All functions are self-initializing and thread-safe.


Function Name                                          | Description
------------------------------------------------------ | ----------------------------------------------
[**PAPI\_flops\_rate**]() (int event, ...)             | Simplified call to get Mflops/s (floating point operation rate), real and processor time. See [Doxygen documentation](Link URL) for more details.
[**PAPI\_flips\_rate**]() (int event, ...)             | Simplified call to get Mflips/s (floating point instruction rate), real and processor time. See [Doxygen documentation](Link URL) for more details.
[**PAPI\_epc**]() (int event, ...)                     | Simplified call to get arbitrary events per cycle, real and processor time. See [Doxygen documentation](Link URL) for more details.
[**PAPI\_ipc**]() (...)                                | Simplified call to get instructions per cycle, real and processor time. See [Doxygen documentation](Link URL) for more details.

## Example
The following code example shows how to get Mflops/s (floating point operation rate).
```c
#include <stdio.h>
#include <stdlib.h>
#include "papi.h"

int main()
{ 
  float real_time, proc_time, mflops;
  long long flpops;
  float ireal_time, iproc_time, imflops;
  long long iflpops;
  int retval;

  if ( (retval = PAPI_flops_rate(PAPI_FP_OPS,&ireal_time,&iproc_time,&iflpops,&imflops)) < PAPI_OK )
  { 
    printf("Could not initialise PAPI_flops \n");
    printf("Your platform may not support floating point operation event.\n"); 
    printf("retval: %d\n", retval);
    exit(1);
  }

  your_slow_code();

  
  if ( (retval = PAPI_flops_rate(PAPI_FP_OPS,&real_time, &proc_time, &flpops, &mflops)) < PAPI_OK )
  {    
    printf("retval: %d\n", retval);
    exit(1);
  }


  printf("Real_time: %f Proc_time: %f flpops: %lld MFLOPS: %f\n", 
         real_time, proc_time, flpops, mflops);

  exit(0);
}
```    

## Possible output
```c
Real_time: 0.000053 Proc_time: 0.000052 flpops: 7976 MFLOPS: 153.384613
```