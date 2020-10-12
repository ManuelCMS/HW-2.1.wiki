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
Both techniques previously mentioned can be used for this purpose, and the results are quite similar. The code first declares the use of OpenMP using the respective header, and then declares the size of the matrices to be multiplied, as well as the size of the product matrix to be obtained. For this example, the original matrices have a predetermined size; since they are square matrices, the product matrix is always the same size as the originals. This first matrices arefilled with arbitrary values, one going from `0` to n, where `n` is the size of the matrix, and the second one includes the even numbers from `0` to `2*n`. 

Once the matrix has been filled, the multiplication is performed using either the Unrolled or Unrolled and Jammed algorithm, specified in a separate function. Using the OpenMP instruction `omp_get_wtime()` before and after this process, we can estimate the execution time of the multiplication. The product is saved to the product array `p`.

Lastly, a new text file is opened and the product matrix is parsed, printing its contents in the output file and then closing it.

## Unrolled
``` C
 //Import libraries
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

//functions to multiply the matrix and print the results
void multiply(int a, int b, int c, double m1[a*b], double m2[b*c], double p[a*c]);
void print_txt(FILE* fptr, int a, int c, double m1[a*c]);

int main(){
	//Variables declaration
	FILE* fptr;
	fptr = fopen("matrix_result.txt", "w");
	double t1, t2, time;
	int a, b, c;
	a = 100;
	b = 100;
	c = 100;
	double m1[a*b], m2[b*c], p[a*c];
	//filling the matrices with arbitrary values
	for(int i = 0; i < a; i++){
		for(int j = 0; j < b; j++){
			m1[(i*b)+j] = (double)j;
		}
	}
	for(int i = 0; i < b; i++){
		for(int j = 0; j < c; j++){
			m2[(i*c)+j] = (double)2*j;
		}
	}

	t1 = omp_get_wtime();
	multiply(a, b, c, m1, m2, p);	//Perform multiplication
	t2 = omp_get_wtime();
	time = t2 - t1; //execution time
	printf("Time = %f\b",time);
	//Store results
	print_txt(fptr, a, c, p);
	fclose(fptr);

	return 0;
}

//Unrolled multiplication
void multiply(int a, int b, int c, double m1[a*b], double m2[b*c], double p[a*c]){
	for(int j = 0; j < c; j+=2){
		for(int i = 0; i < a; i++){
			p[(i*c)+j] = 0;
			for(int k = 0; k < b; k++){
				p[(i*c)+j] += (m1[(i*b)+k]*m2[(k*c)+j]);
			}
		}
		for(int i = 0; i < a; i++){
			p[(i*c)+j+1] = 0;
			for(int k = 0; k < b; k++){
				p[(i*c)+j+1] += (m1[(i*b)+k]*m2[(k*c)+j+1]);
			}
		}
	}
}

 //product of the multiplication is written to the text file
void print_txt(FILE* fptr, int a, int c, double m1[a*c]){
	for(int i = 0; i < a; i++){
		for(int j = 0; j < c; j++){
			fprintf(fptr, "%f ", m1[(i*c)+j]);
		}
		fprintf(fptr, "\b");
	}
}
```

## Unrolled and Jammed
``` C
//Import libraries
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

//functions to multiply the matrix and print the results
void multiply(int a, int b, int c, double m1[a*b], double m2[b*c], double p[a*c]);
void print_txt(FILE* fptr, int a, int c, double m1[a*c]);

int main(){
	//Variables declaration
	FILE* fptr;
	fptr = fopen("unrolledjammed.txt", "w");
	double t1, t2, time;
	int a, b, c;
	a = 100;
	b = 100;
	c = 100;
	double m1[a*b], m2[b*c], p[a*c];
  //filling the matrices with arbitrary values
	for(int i = 0; i < a; i++){
		for(int j = 0; j < b; j++){
			m1[(i*b)+j] = (double)j;
		}
	}
	for(int i = 0; i < b; i++){
		for(int j = 0; j < c; j++){
			m2[(i*c)+j] = (double)2*j;
		}
	}

	t1 = omp_get_wtime();
	multiply(a, b, c, m1, m2, p);	//Perform multiplication
	t2 = omp_get_wtime();
	time = t2 - t1; //execution time
	printf("Time = %f\b",time);
	//Store results
	print_txt(fptr, a, c, p);
	fclose(fptr);

	return 0;
}

//Unrolled and Jammed multiplication
void multiply(int a, int b, int c, double m1[a*b], double m2[b*c], double p[a*c]){
	for(int j = 0; j < c; j+=2){
		for(int i = 0; i < a; i++){
			p[(i*c)+j] = 0;
			p[(i*c)+j+1] = 0;
			for(int k = 0; k < b; k++){
				p[(i*c)+j] += (m1[(i*b)+k]*m2[(k*c)+j]);
				p[(i*c)+j+1] += (m1[(i*b)+k]*m2[(k*c)+j+1]);
			}
		}
	}
}

 //product of the multiplication is written to the text file
void print_txt(FILE* fptr, int a, int c, double m1[a*c]){
	for(int i = 0; i < a; i++){
		for(int j = 0; j < c; j++){
			fprintf(fptr, "%f ", m1[(i*c)+j]);
		}
		fprintf(fptr, "\b");
	}
}


``` 