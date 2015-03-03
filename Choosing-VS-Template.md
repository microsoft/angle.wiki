## Choosing a Visual Studio template

We have several Visual Studio templates available [here](https://github.com/MSOpenTech/angle/tree/ms-master/templates/). This wiki page can help you decide which one is most suitable for your app.

### Universal 8.1 XAML App for OpenGL ES

After installation, this template can be found in the new project menu under:
"Store Apps -> Universal Apps -> XAML App for OpenGL ES (Universal Apps)"

This template is for Windows Store applications on Windows 8.1 and Windows Phone 8.1. It:

* Allows you to use other XAML content in your app (e.g. advertising) 
* Resizes and rotates the EGL window surface upon device rotation on all platforms

### Universal 8.1 App for OpenGL ES (a.k.a. 'CoreWindow')

After installation, this template can be found in the new project menu under:
"Store Apps -> Universal Apps -> App for OpenGL ES (Universal Apps)"

This template is for Windows Store applications on Windows 8.1 and Windows Phone 8.1. It:

* Removes the small overhead associated with XAML (e.g. memory usage)
* Does not resize or rotate the EGL window surface upon device rotation on Windows Phone. You must rotate your app's content yourself.

### Win32 Application for OpenGL ES

This template is for classic Windows desktop applications on Windows 8.1 (and potentially below).