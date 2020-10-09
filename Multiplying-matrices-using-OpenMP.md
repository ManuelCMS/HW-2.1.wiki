Using some of the OpenMP tools we can improve the performance of some computer operations such as a multiplication of large matrices. A techinique that can also effectively reduce the execution time of a cycle is _Loop Unrolling_. For bidimensional data arrays, such as matrices, the _Unrolled_ and _Unrolled and Jammed_ algorithms can perform this loop unrolling. An example of this techniques is as follows.

# Original
```
for (int j = 0; j<n; j++)
```

# Unrolled
An example for the Unrolled algorithm is ¿s