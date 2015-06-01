Ready-to-use binaries of ANGLE are distributed via [NuGet](http://www.nuget.org).  This page describes how to install the ANGLE NuGet packages into your project. 

The ANGLE NuGet packages work with Visual Studio 2013 Update 4 or newer, including Visual Studio 2015.  These instructions assume that you are using Visual Studio 2013 Update 4 as the IDE.  For using ANGLE NuGet packages with newer versions of Visual Studio, check the [NuGet documentation](http://docs.nuget.org/) for more information on using NuGet.

Requirements:
=====
- Visual Studio 2013 Update 4 or newer
- Active internet connection

Steps to install the NuGet package in your Windows 8.1 and/or Windows Phone 8.1 project:
=====
1. Right click on the solution and select "Manage NuGet Packages For Solution..." from the context menu.
2. When the "Manage NuGet Packages" dialog opens, make sure Online | nuget.org is selected as the source in the left pane.
3. In the search box (top right of dialog), search for ANGLE.
4. Select the "ANGLE for Windows Store" entry and click Install.
5. In the "Select Projects" dialog, make sure all projects using ANGLE are selected and click OK.  
6. Click Close in the bottom right of the "Manage NuGet Packages" dialog.  

Steps for including ANGLE in your project code:
=====
1. In Solution Explorer, open pch.h for editing.
2. Add the following lines to the header:
    #include <EGL\egl.h>
    #include <GLES2\gl2.h>
    #include <GLES2\gl2ext.h>
3. Compile your app.  There should be no build errors.

From here, add your OpenGL ES code to your app.  Because the header references for ANGLE are added to pch.h, you’ll be able to reference ANGLE from within both projects (Windows, Windows Phone) without needing to re-include them into each individual file using GL ES calls.  

