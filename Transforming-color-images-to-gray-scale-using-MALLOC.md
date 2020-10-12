# MALLOC
MALLOC is a memory allocation method in C. It is used to dynamically allocate a single block of memory with an specified size. It's used as a pointer, of type void by default but that can be cast into any other type, and it's initialized with a default garbage value. The syntax for this method is as follows. 

``` C
ptr = (cast-type*) malloc(byte-size)
```

Using MALLOC can be useful when working with large arrays of data, with a known size, since it allocates a fixed memory space that can be easily referenced when the information contained in the array is needed. One important application of this method can be seen when working with image files. These files have a fixed size, which can be translated into an array of data from each pixel in the picture; by allocating memory dynamically, working with images can be optimized to obtain shorter execution times.



# Transforming images

## Without MALLOC

## With MALLOC