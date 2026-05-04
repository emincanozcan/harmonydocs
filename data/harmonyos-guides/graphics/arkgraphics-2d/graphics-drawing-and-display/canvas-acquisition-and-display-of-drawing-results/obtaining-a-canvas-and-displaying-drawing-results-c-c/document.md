# Obtaining a Canvas and Displaying Drawing Results (C/C++)

#### Overview

Canvas provides the capability of drawing and processing basic graphics on the screen. You can use Canvas to implement custom drawing effects to enhance user experience.

Canvas is the core of graphics drawing. All drawing operations mentioned in this topic (including drawing basic graphics, text, and images, and performing graphic transformation) are based on Canvas.

In C/C++, you can obtain a canvas in either of the following ways: obtaining a canvas that can be directly displayed; obtaining an offscreen canvas. The former does not require additional operations after the drawing API is called, and the latter requires existing display approaches to display the drawing result.

#### Available APIs

The following table lists the APIs for creating a canvas. For details, see [drawing\_canvas.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-drawing-canvas-h).

| API | Description |
| :-- | :-- |
| OH\_Drawing\_Canvas\* OH\_Drawing\_CanvasCreate (void) | Creates a canvas object. |
| void OH\_Drawing\_CanvasBind (OH\_Drawing\_Canvas\*, OH\_Drawing\_Bitmap\*) | Binds a bitmap to a canvas so that the content drawn on the canvas is output to the bitmap. |
| OH\_Drawing\_Canvas\* OH\_Drawing\_SurfaceGetCanvas (OH\_Drawing\_Surface \*) | Obtains a canvas from a surface object. |

#### Obtaining a Canvas That Can Be Directly Displayed

You can obtain a canvas that can be directly displayed via XComponent.

1.  Add link libraries.
    
    Add the following link libraries to **src/main/cpp/CMakeLists.txt** of the Native project.
    
    // CMakeLists.txt
    target\_link\_libraries(entry PUBLIC libnative\_drawing.so)
    
2.  Import the required header files.
    
    // sample\_graphics.h
    #include <native\_drawing/drawing\_canvas.h>
    
    // sample\_graphics.cpp
    #include <native\_drawing/drawing\_surface.h>
    
3.  Obtain the **BufferHandle** object from the **NativeWindow** corresponding to XComponent. For details about **NativeWindow** APIs, see [\_native\_window](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-nativewindow).
    
    // sample\_graphics.cpp
    uint64\_t width, height;
    // Obtain NativeWindow and its width and height from XComponent.
    OHNativeWindow \*nativeWindow;
    int32\_t usage = NATIVEBUFFER\_USAGE\_CPU\_READ | NATIVEBUFFER\_USAGE\_CPU\_WRITE | NATIVEBUFFER\_USAGE\_MEM\_DMA;
    int ret = OH\_NativeWindow\_NativeWindowHandleOpt(nativeWindow, SET\_USAGE, usage);
    if (ret != 0) {
        return;
    }
    
    struct NativeWindowBuffer \*buffer = nullptr;
    int fenceFd = 0;
    ret = OH\_NativeWindow\_NativeWindowRequestBuffer(nativeWindow, &buffer, &fenceFd);
    if (ret != 0) {
        return;
    }
    
    BufferHandle\* bufferHandle = OH\_NativeWindow\_GetBufferHandleFromNative(buffer);
    
4.  Obtain the corresponding memory address from the buffer handle.
    
    // sample\_graphics.cpp
    uint32\_t\* mappedAddr = static\_cast<uint32\_t \*>(mmap(bufferHandle->virAddr, bufferHandle->size, PROT\_READ | PROT\_WRITE, MAP\_SHARED, bufferHandle->fd, 0));
    
5.  Create a window canvas.
    
    // sample\_graphics.cpp
    // Method 1 for creating a bitmap: Use OH\_Drawing\_BitmapCreateFromPixels to create cScreenBitmap\_ of the OH\_Drawing\_Bitmap\* type.
    // OH\_Drawing\_Image\_Info screenImageInfo = {static\_cast<int32\_t>(width), static\_cast<int32\_t>(height), COLOR\_FORMAT\_RGBA\_8888, ALPHA\_FORMAT\_OPAQUE};
    // OH\_Drawing\_Bitmap\* cScreenBitmap\_ = OH\_Drawing\_BitmapCreateFromPixels(&screenImageInfo, mappedAddr, bufferHandle->stride);
    // Method 2 for creating a bitmap: Use OH\_Drawing\_BitmapCreate to create cScreenBitmap\_ of the OH\_Drawing\_Bitmap\* type.
    cScreenBitmap\_ = OH\_Drawing\_BitmapCreate();
    // Define the pixel format of the bitmap.
    OH\_Drawing\_BitmapFormat cFormat{COLOR\_FORMAT\_RGBA\_8888, ALPHA\_FORMAT\_OPAQUE};
    // Set the pixel format for the bitmap.
    uint32\_t width = static\_cast<uint32\_t>(bufferHandle\_->stride / 4);
    OH\_Drawing\_BitmapBuild(cScreenBitmap\_, width, height\_, &cFormat);
    OH\_Drawing\_Canvas\* screenCanvas = OH\_Drawing\_CanvasCreate();
    OH\_Drawing\_CanvasBind(screenCanvas, cScreenBitmap\_);
    
6.  Use the canvas obtained in the previous step to perform custom drawing operations.
    
7.  Use XComponent to complete the display.
    
    // sample\_graphics.cpp
    Region region {nullptr, 0};
    OH\_NativeWindow\_NativeWindowFlushBuffer(nativeWindow, buffer, fenceFd, region);
    

#### Obtaining and Displaying an Offscreen Canvas

There are two types of offscreen canvas: CPU backend canvas and GPU backend canvas, both of which rely on XComponent to display the drawing result on the screen. Due to historical reasons, early canvases are all CPU backend canvases. Currently, GPU backend canvases are supported. The parallel computing capability of the GPU is stronger and more suitable for graphics drawing. However, the GPU backend canvas does not support some scenarios, for example, complex paths. The drawing performance of short texts is also inferior to that of the CPU backend canvas.

## Creating and Displaying a CPU Backend Canvas

Currently, the drawing of C/C++ APIs depends on **NativeWindow**. The CPU backend canvas needs to be drawn offscreen first to generate a bitmap or pixel map (supported since API version 20), and then displayed on the screen through XComponent.

Method 1: Create a canvas by binding a bitmap.

1.  Import the required header files.
    
    // sample\_graphics.h
    #include <native\_drawing/drawing\_canvas.h>
    #include <native\_drawing/drawing\_bitmap.h>
    
2.  Create a canvas based on the CPU. You need to create a bitmap object by calling **OH\_Drawing\_BitmapCreate()** (for details, see [Drawing Images](../../primitive-drawing/drawing-images-c-c/document.md)) and bind the bitmap to the canvas by calling **OH\_Drawing\_CanvasBind()**. In this way, the content drawn on the canvas can be output to the bitmap.
    
    // sample\_graphics.cpp
    // Creates an OH\_Drawing\_Bitmap object.
    OH\_Drawing\_Bitmap\* bitmap = OH\_Drawing\_BitmapCreate();
    OH\_Drawing\_BitmapFormat cFormat{COLOR\_FORMAT\_RGBA\_8888, ALPHA\_FORMAT\_PREMUL};
    // Set the bitmap width and height as required.
    uint32\_t width = 800;
    uint32\_t height = 800;
    // Initialize the bitmap.
    OH\_Drawing\_BitmapBuild(bitmap, width, height, &cFormat);
    // Create an OH\_Drawing\_Canvas object.
    OH\_Drawing\_Canvas\* bitmapCanvas = OH\_Drawing\_CanvasCreate();
    // Bind the canvas to the bitmap. The content drawn on the canvas will be output to the memory of the bitmap.
    OH\_Drawing\_CanvasBind(bitmapCanvas, bitmap);
    
    To set the background to white, perform the following steps:
    
    // sample\_graphics.cpp
    OH\_Drawing\_CanvasClear(bitmapCanvas, OH\_Drawing\_ColorSetArgb(0xFF, 0xFF, 0xFF, 0xFF));
    
3.  Draw the bitmap created in the previous step to the [canvas](#obtaining-a-canvas-that-can-be-directly-displayed).
    
    // sample\_graphics.cpp
    OH\_Drawing\_CanvasDrawBitmap(screenCanvas, bitmap, 0, 0);
    

Method 2: Create a canvas using a pixel map. This method is supported since API version 20.

A pixel map is a unified data structure used to represent images in the system. Compared with bitmaps provided by the drawing module, pixel maps are more universal and can better leverage the system capabilities.

1.  Add link libraries.
    
    Add the following link libraries to **src/main/cpp/CMakeLists.txt** of the Native project.
    
    // CMakeLists.txt
    target\_link\_libraries(entry PUBLIC libhilog\_ndk.z.so libpixelmap.so)
    
2.  Import the required header files.
    
    // sample\_graphics.cpp
    #include <multimedia/image\_framework/image/pixelmap\_native.h>
    
    // sample\_graphics.cpp
    #include <native\_drawing/drawing\_pixel\_map.h>
    
3.  You need to create a pixel map object by calling **OH\_Drawing\_PixelMapGetFromOhPixelMapNative()** (for details, see [Drawing Images](../../primitive-drawing/drawing-images-c-c/document.md)), and create a canvas by calling **OH\_Drawing\_CanvasCreateWithPixelMap()** based on the pixel map object.
    
    // sample\_graphics.cpp
    // Image width and height.
    uint32\_t width = 600;
    uint32\_t height = 400;
    // Set the pixel map format (length, width, color type, and alpha type).
    OH\_Pixelmap\_InitializationOptions \*createOps = nullptr;
    OH\_PixelmapInitializationOptions\_Create(&createOps);
    OH\_PixelmapInitializationOptions\_SetWidth(createOps, width);
    OH\_PixelmapInitializationOptions\_SetHeight(createOps, height);
    OH\_PixelmapInitializationOptions\_SetPixelFormat(createOps, PIXEL\_FORMAT\_RGBA\_8888);
    OH\_PixelmapInitializationOptions\_SetAlphaType(createOps, PIXELMAP\_ALPHA\_TYPE\_UNKNOWN);
    // Byte length. Each RGBA\_8888 pixel occupies 4 bytes.
    size\_t bufferSize = width \* height \* 4;
    void \*buffer = malloc(bufferSize);
    // Create an OH\_PixelmapNative object.
    OH\_PixelmapNative \*pixelMapNative = nullptr;
    OH\_PixelmapNative\_CreatePixelmap(static\_cast<uint8\_t \*>(buffer), bufferSize, createOps, &pixelMapNative);
    // Create an OH\_Drawing\_PixelMap object.
    OH\_Drawing\_PixelMap \*pixelMap = OH\_Drawing\_PixelMapGetFromOhPixelMapNative(pixelMapNative);
    // Create an OH\_Drawing\_Canvas object.
    OH\_Drawing\_Canvas\* pixelmapCanvas = OH\_Drawing\_CanvasCreateWithPixelMap(pixelMap);
    
    To set the background to white, perform the following steps:
    
    OH\_Drawing\_CanvasClear(pixelmapCanvas, OH\_Drawing\_ColorSetArgb(0xFF, 0xFF, 0xFF, 0xFF));
    
4.  Draw the pixel map created in the previous step to the [canvas](#obtaining-a-canvas-that-can-be-directly-displayed).
    
    // sample\_graphics.cpp
    // Cropping area of the pixels in the pixel map.
    OH\_Drawing\_Rect \*src = OH\_Drawing\_RectCreate(0, 0, width, height);
    // Area displayed on the canvas.
    OH\_Drawing\_Rect \*dst = OH\_Drawing\_RectCreate(0, 0, width, height);
    // Sampling option object.
    OH\_Drawing\_SamplingOptions\* samplingOptions = OH\_Drawing\_SamplingOptionsCreate(
        OH\_Drawing\_FilterMode::FILTER\_MODE\_LINEAR, OH\_Drawing\_MipmapMode::MIPMAP\_MODE\_LINEAR);
    // Draw the pixel map.
    OH\_Drawing\_CanvasDrawPixelMapRect(screenCanvas, pixelMap, src, dst, samplingOptions);
    

## Creating and Displaying a GPU Backend Canvas

A GPU backend canvas is a canvas that is drawn based on the GPU. The parallel computing capability of the GPU is better than that of the CPU. It is applicable to scenarios where images or large areas are drawn. However, the GPU backend canvas currently cannot draw complex paths. Similar to the CPU backend canvas, drawing using the C/C++ APIs depends on XComponent. The GPU backend canvas needs to be drawn offscreen and then displayed on the screen through XComponent.

1.  Currently, the creation of the GPU backend canvas depends on the EGL capability. You need to add the dynamic dependency library of the EGL to the **CMakeLists.txt** file.
    
    // CMakeLists.txt
    libEGL.so
    
2.  Import the required header files.
    
    // sample\_graphics.h
    #include <EGL/egl.h>
    #include <EGL/eglext.h>
    
    // sample\_graphics.cpp
    #include <native\_drawing/drawing\_gpu\_context.h>
    #include <native\_drawing/drawing\_surface.h>
    
3.  Initialize the EGL context.
    
    // sample\_graphics.h
    // Initialize context-related parameters.
    EGLDisplay mEGLDisplay = EGL\_NO\_DISPLAY;
    EGLConfig mEGLConfig = nullptr;
    EGLContext mEGLContext = EGL\_NO\_CONTEXT;
    EGLSurface mEGLSurface = nullptr;
    
    // sample\_graphics.cpp
    // Initialize context-related configurations.
    EGLConfig getConfig(int version, EGLDisplay eglDisplay)
    {
       int attribList\[\] = {EGL\_SURFACE\_TYPE,
                            EGL\_WINDOW\_BIT,
                            EGL\_RED\_SIZE,
                            8,
                            EGL\_GREEN\_SIZE,
                            8,
                            EGL\_BLUE\_SIZE,
                            8,
                            EGL\_ALPHA\_SIZE,
                            8,
                            EGL\_RENDERABLE\_TYPE,
                            EGL\_OPENGL\_ES2\_BIT,
                            EGL\_NONE};
       EGLConfig configs = NULL;
       int configsNum;
    
       if (!eglChooseConfig(eglDisplay, attribList, &configs, 1, &configsNum)) {
          return NULL;
       }
    
       return configs;
    }
    
    // Call InitializeEglContext where the EGL context needs to be initialized.
    int32\_t InitializeEglContext(EGLDisplay mEGLDisplay, EGLConfig mEGLConfig,
       EGLContext mEGLContext, EGLSurface mEGLSurface)
    {
       mEGLDisplay = eglGetDisplay(EGL\_DEFAULT\_DISPLAY);
       if (mEGLDisplay == EGL\_NO\_DISPLAY) {
          return -1;
       }
    
       EGLint eglMajVers;
       EGLint eglMinVers;
       if (!eglInitialize(mEGLDisplay, &eglMajVers, &eglMinVers)) {
          mEGLDisplay = EGL\_NO\_DISPLAY;
          return -1;
       }
    
       int version = 3;
       mEGLConfig = getConfig(version, mEGLDisplay);
       if (mEGLConfig == nullptr) {
          return -1;
       }
    
       int attribList\[\] = {EGL\_CONTEXT\_CLIENT\_VERSION, 2, EGL\_NONE};
    
       mEGLContext = eglCreateContext(mEGLDisplay, mEGLConfig, EGL\_NO\_CONTEXT, attribList);
    
       EGLint attribs\[\] = {EGL\_WIDTH, 1, EGL\_HEIGHT, 1, EGL\_NONE};
       mEGLSurface = eglCreatePbufferSurface(mEGLDisplay, mEGLConfig, attribs);
       if (!eglMakeCurrent(mEGLDisplay, mEGLSurface, mEGLSurface, mEGLContext)) {
          return -1;
       }
       
       return 0;
    }
    
4.  Create a GPU backend canvas. The GPU backend canvas needs to be obtained using the surface object. You need to create a surface object first. For details about the surface APIs, see [drawing\_surface.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-drawing-surface-h). Create a drawing context by calling **OH\_Drawing\_GpuContextCreateFromGL**, create a surface object by passing the context as a parameter, and obtain the canvas from the surface by calling **OH\_Drawing\_SurfaceGetCanvas**.
    
    // sample\_graphics.cpp
    // Set the width and height as required.
    int32\_t cWidth = 800;
    int32\_t cHeight = 800;
    // Set the image, including the width, height, color format, and alpha format.
    OH\_Drawing\_Image\_Info imageInfo = {cWidth, cHeight, COLOR\_FORMAT\_RGBA\_8888, ALPHA\_FORMAT\_PREMUL};
    // GPU context options.
    OH\_Drawing\_GpuContextOptions options{false};
    // Create a drawing context that uses OpenGL (GL) as its GPU backend.
    OH\_Drawing\_GpuContext \*gpuContext = OH\_Drawing\_GpuContextCreateFromGL(options);
    // Create a surface object.
    OH\_Drawing\_Surface \*surface = OH\_Drawing\_SurfaceCreateFromGpuContext(gpuContext, true, imageInfo);
    // Create a canvas object.
    OH\_Drawing\_Canvas\* gpuCanvas = OH\_Drawing\_SurfaceGetCanvas(surface);
    
    To set the background to white, perform the following steps:
    
    // sample\_graphics.cpp
    OH\_Drawing\_CanvasClear(gpuCanvas, OH\_Drawing\_ColorSetArgb(0xFF, 0xFF, 0xFF, 0xFF));
    
5.  Copy the drawing result in the previous step to the [canvas](#obtaining-a-canvas-that-can-be-directly-displayed).
    
    // sample\_graphics.cpp
    void\* dstPixels = malloc(cWidth \* cHeight \* 4); // 4 for rgba
    OH\_Drawing\_CanvasReadPixels(gpuCanvas, &imageInfo, dstPixels, 4 \* cWidth, 0, 0);
    OH\_Drawing\_Bitmap\* bitmap = OH\_Drawing\_BitmapCreateFromPixels(&imageInfo, dstPixels, 4 \* cWidth);
    OH\_Drawing\_CanvasDrawBitmap(screenCanvas, bitmap, 0, 0);
    
6.  Destroy the EGL context after using it.
    
    // sample\_graphics.cpp
    // Call DeInitializeEglContext to destroy the EGL context.
    void DeInitializeEglContext(EGLDisplay mEGLDisplay, EGLContext mEGLContext, EGLSurface mEGLSurface)
    {
       // The following three methods return values to determine whether the EGL context is successfully destroyed. Debug the methods if necessary.
       eglDestroySurface(mEGLDisplay, mEGLSurface);
       eglDestroyContext(mEGLDisplay, mEGLContext);
       eglTerminate(mEGLDisplay);
    
       mEGLSurface = NULL;
       mEGLContext = NULL;
       mEGLDisplay = NULL;
    }
