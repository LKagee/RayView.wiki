# r_setupSDL
Initialize sdl struct elements.

## Header File
Defined in: [render.h](https://github.com/LKagee/RayView/blob/main/src/include/render.h)

## Syntax
`void* r_setupSDL(sdl* SDL, int viewport_width, int viewport_height);`

## Function Parameters

| [sdl](https://github.com/LKagee/RayView/blob/main/src/include/render.h#L21)*    | SDL |  An sdl structure needed to access viewport_width, viewport_height, window, window_surface, and surface members.   |
| :--------: | :-------: | :------ |
| int      | viewport_width    | The width of the window in pixels.        |
| int      | viewport_height   | The height of the window in pixels.       |


## Return Value
([sdl*](https://github.com/LKagee/RayView/blob/main/src/include/render.h#L21)) Pointer to sdl structure argument, NULL if something is wrong.

## Details
Despite the parameter names, the SDL window is visualized as the canvas while the given PPM file is the viewport. This makes it easier to translate screen coordinates (x and y position of the pixel we are on) to PPM coordinates (index of RGB values in an array).

## Version
This function has been available since RayView 1.0.0.