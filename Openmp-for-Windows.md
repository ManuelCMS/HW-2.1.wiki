When uding Windows as the operative system, by installing most C/C++ compilers OpenMP will be installed by default. Using the MinGW Installation manager, the missing libraries (if there are any) needed to compile the C code with OpenMP can be installed. 

![MinGW Installation Manager](https://a.fsdn.com/con/app/proj/mingw/screenshots/mingw-get-1.png/max/max/1)

This allows the user to implement its functions by simply importing the library at the begining of the code. Afterwards, the user can also set the number of threads to be used by the OpenMP instructions.



```C
#include <omp.h> //import Openmp library
#define NUM_THREADS 60 //semi arbitrary number of threads
omp_set_num_threads(NUM_THREADS); //instruction to allocate the threads to be used
```

OpenMP offers different tools to parallelize the execution of the program in order to adjust the workload as needed in each specific case. First, a parallel block must be created in order to contain the instructions to be parallelized:

```C
#pragma omp parallel
{
//parallelized instructions
}
```
Some of the tools supplied by this library include:

```C
#pragma omp for
#pragma omp sections
#pragma omp single
```
The first instruction, `#pragma omp for`, distributes the iterations among the allocated threads. On the other hand, `#pragma omp sections` distributes the workload independently in each of its sections. And finally, `#pragma omp single`, forces one single thread to execute the specified instructions.


    

