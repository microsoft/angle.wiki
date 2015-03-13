### Overview
* Allows apps to run at a lower resolution than the device, improving their framerate
* Apps are automatically scaled to the full window size for free using the hardware scaler
* Great for high-resolution devices with weaker GPUs
* Only supported in Windows Store apps

***

### Introduction

The default sizes managed by ANGLE for rendering surfaces may not be ideal for your application.  Larger or smaller sizes can be specified directly during surface creation.  This is done by using an IPropertySet configured with a defined set of properties located in angle_windowsstore.h as the IInspectable native window type.

Specifying a smaller size may result in a performance gain.

Note: The custom-sized rendering surface will be automatically scaled to fit the entire SwapChainPanel control or CoreWindow.

***

### Example Usage

    // Create a PropertySet and initialize with the EGLNativeWindowType (CoreWindow or SwapChainPanel).
    PropertySet^ properties = ref new PropertySet();
    properties->Insert(ref new String(EGLNativeWindowTypeProperty), swapChainPanel); 

    // Add EGLRenderSurfaceSizeProperty to the surface creation properties.
    SizerenderSurfaceSize(800, 600);
    properties->Insert(ref new String(EGLRenderSurfaceSizeProperty), PropertyValue::CreateSize(renderSurfaceSize));

    EGLSurface surface = EGL_NO_SURFACE;
    surface = eglCreateWindowSurface(mEglDisplay, mEglConfig,
                                     reinterpret_cast<IInspectable*>(properties), NULL);

    if (surface == EGL_NO_SURFACE)
    {
        throwException::CreateException(E_FAIL, L"Failed to create EGL surface");
    }