### Overview

We have several Visual Studio templates available [here](https://github.com/MSOpenTech/angle/tree/ms-master/templates/). Once you’ve installed the templates, you’ll be able to go “File -> New -> Project” in Visual Studio and easily create apps for OpenGL ES!

![](https://msopentech.com/wp-content/uploads/debug-angle.png)

This wiki page can help you decide which template is most suitable for your app.

***

### Windows Universal App for OpenGL ES (Windows 10)

After installation, this template can be found in Visual Studio 2015 in the "File -> New -> Project" menu, under:

    Visual C++ -> Windows -> Windows Universal -> App for OpenGL ES (Windows Universal)

This template is for Windows apps on Windows 10. It removes the small overhead associated with XAML.

### Windows Universal XAML App for OpenGL ES (Windows 10)

After installation, this template can be found in Visual Studio 2015 in the "File -> New -> Project" menu, under:

    Visual C++ -> Windows -> Windows Universal -> XAML App for OpenGL ES (Windows Universal)

This template is for Windows apps on Windows 10. It allows you to use other XAML content in your app (e.g. advertising)

### Universal 8.1 XAML App for OpenGL ES

After installation, this template can be found in the new project menu under:

    Store Apps -> Universal Apps -> XAML App for OpenGL ES (Universal Apps)

This template is for Windows Store applications on Windows 8.1 and Windows Phone 8.1. It:

* Allows you to use other XAML content in your app (e.g. advertising) 
* Resizes and rotates the EGL window surface upon device rotation on all platforms

### Universal 8.1 App for OpenGL ES (a.k.a. 'CoreWindow')

After installation, this template can be found in the new project menu under:

    Store Apps -> Universal Apps -> App for OpenGL ES (Universal Apps)

This template is for Windows Store applications on Windows 8.1 and Windows Phone 8.1. It:

* Removes the small overhead associated with XAML (e.g. memory usage)
* Does not resize or rotate the EGL window surface upon device rotation on Windows Phone. You must rotate your app's content yourself.

### Win32 Application for OpenGL ES

This template is for classic Windows desktop applications on Windows 10 or Windows 8.1 (and potentially below).