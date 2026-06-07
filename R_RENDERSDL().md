# r_renderSDL
Draw pixels to SDL surface.

## Header File
Defined in: [render.h](https://github.com/LKagee/RayView/blob/main/src/include/render.h)

## Syntax
`void* r_renderSDL(sdl* SDL, ppm* PPM);` 

## Function Parameters

| [sdl](https://github.com/LKagee/RayView/blob/main/src/include/render.h#L21)*    | SDL |  An sdl structure needed to access the viewport_width and viewport_height members|
| :--------: | :-------: | :------ |
|  [ppm](https://github.com/LKagee/RayView/blob/main/src/include/ppm.h#L31)*       | PPM    | A ppm structure needed to access the image_width. image_height, and vertices members        |



## Return Value
([ppm*](https://github.com/LKagee/RayView/blob/main/src/include/ppm.h#L31)) Pointer to sdl structure argument, NULL if something is wrong.

## Details
The conversion between PPM image coordinates (viewport) and screen pixel coordinates (canvas) is simply the equations: viewport_x = (screen_x*viewport_w)/screen_w, and viewport_y = (screen_y*viewport_h)/screen_h. To understand this, you must understand how the screen is divided in relation to the PPM image. If the PPM image is 3x2 where 3 is the width and 2 is the height, then for a 300x200 screen we must write 100 pixels to the screen for every singular pixel (or RGB value) on the PPM image. So in our equation, viewport_x is 1 when screen_x is 100 which represents one "pixel" on the PPM image, which we can use along with the viewport_y coordinate to find what index the PPM pixels RGB value is.

## Version
This function has been available since RayView 1.0.0.

## See Also
[Computer Graphics from Scratch](https://www.gabrielgambetta.com/computer-graphics-from-scratch/02-basic-raytracing.html)