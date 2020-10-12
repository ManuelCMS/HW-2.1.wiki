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
``` C
#include <stdio.h>
#include <stdlib.h>

int main()
{
    FILE *image, *outputImage, *lecturas;
    image = fopen("sample.bmp","rb");          //Original image
    outputImage = fopen("img2_dd.bmp","wb");    //Transformed image
    int c = 0;

    unsigned char r, g, b;               //Pixel

    for(int i=0; i<54; i++) fputc(fgetc(image), outputImage);    //Copy the header of the original to the output image

    while(!feof(image)){                                        //Read input image pixel's channels
       b = fgetc(image);
       g = fgetc(image);
       r = fgetc(image);

       unsigned char pixel = 0.21*r+0.72*g+0.07*b;  //Obtain grays and write to output image
       fputc(pixel, outputImage);
       fputc(pixel, outputImage);
       fputc(pixel, outputImage);

       c++;
    }

    fclose(image);
    fclose(outputImage);
    printf("%d\n", c);
    return 0;
}
```

## With MALLOC
``` C
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

#define NUM_THREADS 50

int main()
{
    FILE *image, *outputImage, *lecturas;
    image = fopen("sample.bmp","rb");          //Original image
    outputImage = fopen("imgMalloc2.bmp","wb");    //Transformed image
    double t1, t2, time;

    unsigned char r, g, b;               //Pixel

    unsigned char *rgb, *gs;
    rgb = (unsigned char*)malloc(262145*3*sizeof(unsigned char));
    gs = (unsigned char*)malloc(262145*3*sizeof(unsigned char));
    int j = 0;

    for(int i=0; i<54; i++) fputc(fgetc(image), outputImage);   //Copy the header of the original to the output image

    omp_set_num_threads(NUM_THREADS);

    while(!feof(image)){
        *(rgb + j) = fgetc(image);
        j++;
    }

    t1 = omp_get_wtime();
    #pragma omp parallel
    {
           #pragma omp for ordered
           for(int i =0; i < 262145*3; i+=3){ //Read the channels of each pixel
               r = *(rgb + i);
               g = *(rgb + i + 1);
               b = *(rgb + i + 2);
               unsigned char pixel = 0.21*r+0.72*g+0.07*b; //Obtain grays
               //write the gray pixels to the new image
               #pragma omp ordered
               {
                   *(gs + i) = pixel;
                   *(gs + i + 1) = pixel;
                   *(gs + i + 2) = pixel;
               }
           }
    }

    t2 = omp_get_wtime();
    time = t2 - t1;//execution time
    printf("Time = %f\n",time);

    for(int i = 0; i < 262145*3; i++){
        fputc(*(gs + i), outputImage);
    }
    free(rgb);
    free(gs);
    fclose(image);
    fclose(outputImage);
    return 0;
}
```