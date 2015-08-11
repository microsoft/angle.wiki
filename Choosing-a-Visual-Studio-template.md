### Cross Platform Visual Studio 2015 Template

A project template for cross-platform graphics development that uses the ANGLE.WindowsStore NuGet package is available in Visual Studio 2015.

You can install the template from within Visual Studio using the online template gallery or download it from
[here](https://visualstudiogallery.msdn.microsoft.com/61b15204-e6ae-4f9a-a59a-b3d916e1bb3f).

Additional information about how to use the template can be found
[here](http://blogs.msdn.com/b/vcblog/archive/2015/07/30/cross-platform-code-sharing-with-visual-c.aspx).

![Visual Studio 2015 Template](http://blogs.msdn.com/cfs-file.ashx/__key/communityserver-blogs-components-weblogfiles/00-00-00-65-69/4760.New_2D00_Project_2D00_Dialog_2D00_2.png)

### Additional Templates

Additional templates come with this repository and can be found [here](https://github.com/MSOpenTech/angle/tree/ms-master/templates/).
Use these templates if you are compiling ANGLE yourself rather than using the ANGLE.WindowsStore NuGet package or require XAML in your application.
**The Cross Platform Visual Studio 2015 template only supports CoreWindow**.


Once you’ve installed the templates, you’ll be able to go "File -> New -> Project" in Visual Studio and easily create apps for OpenGL ES!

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