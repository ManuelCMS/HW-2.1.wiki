# Loop Unrolling
Using some of the OpenMP tools we can improve the performance of some computer operations such as a multiplication of large matrices. A techinique that can also effectively reduce the execution time of a cycle is _Loop Unrolling_. For bidimensional data arrays, such as matrices, the _Unrolled_ and _Unrolled and Jammed_ algorithms can perform this loop unrolling. An example of this techniques is as follows.

### Original
``` C
for (int j=0; j<n; j++)
for (int i=0; i<n; i++)
a[i][j] = b[i][j]+1
```

### Unrolled
``` C
for (int j=0; j<n; j+=2)
for (int i=0; i<n; i++)
a[i][j] = b[i][j] + 1;
for (int i=0; i<n; i++)
a[i][j+1] = b[i][j+1] + 1;
```

### Unrolled and Jammed
``` C
for (int j=0; j<n; j+=2)
for (int i=0; i<n; i++)
a[i][j]=b[i][j]+1;
a[i][j+1]=b[i][j+1]+1;
```