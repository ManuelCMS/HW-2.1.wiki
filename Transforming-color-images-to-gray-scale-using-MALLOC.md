# MALLOC
MALLOC is a memory allocation method in C. It is used to dynamically allocate a single block of memory with an specified size. It's used as a pointer, of type void by default but that can be cast into any other type, and it's initialized with a default garbage value. The syntax for this method is as follows. 

``` C
ptr = (cast-type*) malloc(byte-size)
```

Using MALLOC can be useful when working with large arrays of data, with a known size, since it allocates a fixed memory space that can be easily referenced when the information contained in the array is needed. One important application of this method can be seen when working with image files. These files have a fixed size, which can be translated into an array of data from each pixel in the picture; by allocating memory dynamically, working with images can be optimized to obtain shorter execution times.



# Transforming images
As previously mentioned, image processing can benefit from using dynamic memory allocation methods. For this example, a transformation from a color image to a gray scale image was performed, with and without using MALLOC. A disadvantage when using this method is that the size of the image must be known in order to allocate enough memory for the array that will contain this data, so the code that does not use MALLOC doesn't have this requirement. 

It is important to remember that the memory space to be allocated in this case has to be equal to the width of the image, times its length, times the number of channels in the image. Since the original image to be read has colors, it has three channels (red, green and blue). The output image has to be the same size, so the value of these three channels per pixel is read and averaged in order to write it thrice in the output image. This average is obtained using the following formula:


`gray pixel = 0.21*Red + 0.72*Green + 0.07*Blue`

It is also worth noting that the size of the image was obtained experimentally for this example, by executing the code without MALLOC first and counting the number of pixels in the image. However, files with the extension `.bmp` have this information already on the header, which could be accessed in order to obtain it directly without needeing to execute any external programs. The algorithm for the transformation is pretty simple and similar for both codes.

## Without MALLOC

## With MALLOC