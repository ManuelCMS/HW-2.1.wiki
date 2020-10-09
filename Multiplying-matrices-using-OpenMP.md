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

# Matrix multiplication
Both techniques previously mentioned can be used for this purpose, and the results are quite similar. The code first declares the use of OpenMP using the respective header, and then declares the size of the matrix to be multiplied, as well as the size of the product matrix to be obtained. For this example, the original matrix is multiplying itself; since it is a square matrix, the product matrix is always the same size as the original. This first matrix is filled with arbitrary values, from 0 to `n`, where `n`is the size of the matrix itself.

Once the matrix has been filled, the multiplication is performed using either the Unrolled or Unrolled and Jammed algorithm. Using the OpenMP instruction `omp_get_wtime()` before and after this process, we can estimate the execution time of the multiplication. The product is saved to teh bidimensional array previously declared.

Lastly, a new text file is opened and the product matrix is parsed, printing its contents in the output file and then closing it.

## Unrolled

## Unrolled and Jammed
``` C
#include <stdio.h>
#include <omp.h>
int n = 100; //size of the square matrix to be multiplied
int main(int argc, char const *argv[]) {
  float mat[n][n];
  float c[n][n];
  double t, t1, t2;
  float num = 1.0;
  int j;
  int i;

  //filling the matrix with arbitrary values
  for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
      mat[i][j] = j;
    }
  }


t1 = omp_get_wtime();
//Unrolled and Jammed multiplication
  for ( i = 0; i < n; i++)
    for ( j = 0; j < n; j++){
      c[i][j] = 0;
      for (int k = 0; k < n; k++)
        c[i][j] = c[i][j] + mat[i][k]*mat[k][j];
    }


    t2 = omp_get_wtime();
    t = t2-t1; //execution time
    printf("\nt = %f \n", t );
      FILE *fptr;
      fptr=fopen("Multiplication.txt","w"); //product of the multiplication is written to the text file
      for (int i = 0; i < n; i++) {
        fprintf(fptr, "| ");
        for (int j = 0; j < n; j++) {
          fprintf(fptr, "|  %f  |", c[i][j]);
        }
        fprintf(fptr, " |\n");
      }
      fclose(fptr);
}
``` 