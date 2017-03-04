This page shares findings or problems we've encountered.

## Local memory :
 - On CPU device, local memory is a regular RAM - same as global memory.
 - On GPU device, very fast on-chip controllable cache.

TBD

### When is local memory used ?

TBD

### Example

TBD

***
## Private memory :

TBD

### When is private memory used ?
 - Used when a). register spilling [1] happens 2). private array is used.

TBD

### Example

TBD

[1] https://en.wikipedia.org/wiki/Register_allocation#Spilling

***
## Tested Devices Information

   Device name                             : Intel(R) Core(TM) i7-4578U CPU @ 3.00GHz

   Device type                             :                                      CPU

   Device version                          :                    OpenCL 2.1 (Build 18)

   Device Profile                          :                             FULL_PROFILE

=====================================================================================

   Global memory cache line size           :                                      64B

   Global memory cache size                :                                 256.00KB

   Global memory cache type                :                         READ_WRITE_CACHE

   Global memory size                      :                                   7.71GB

   Max preferred size of global variables  :                                  64.00KB

   Local memory size                       :                                  32.00KB

   Local memory type                       :                                   GLOBAL

   Max constant arguments count            :                                      480

   Max size of a constant buffer           :                                 128.00KB

   Max global variable size                :                                  64.00KB

   Max size of memory object allocation    :                                   1.93GB

   Max parameter size                      :                                   3.75KB

   Max pipe objects                        :                                       16

   max work group size                     :                                     8192

   max work item dimensions                :                                        3

   max work item size                      :                       [8192, 8192, 8192]

   base address align                      :                                     1024

   Local memory size                       :                                  32.00KB

   The max size of the device queue        :                                   4.00GB

   The size of the device queue            :                                   4.00GB


***
