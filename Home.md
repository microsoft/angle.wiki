# This repository is deprecated.
Please do not use this repository or the ANGLE.WindowStore NuGet package. Instead, please build ANGLE yourself from Google's master ANGLE repository: https://opensource.google.com/projects/angle.

We have upstreamed all changes from Microsoft/ANGLE to the master ANGLE repository.

The wiki below (last updated in 2016) still contains some useful tips when using ANGLE. However, parts of it are likely to be out of date.

## Welcome to the Microsoft ANGLE wiki!

### Navigation

1. [What is ANGLE?](#whatisangle)
2. [Which versions of OpenGL ES are supported?](#whatversions)
3. [Where to get ANGLE](#wheretoget)
4. [Requirements for using ANGLE](#requirements)
5. [Quick start from source](#quickstartfromsource)
6. [Sample code and tutorials](#samplecode)
7. [Improve your ANGLE app's performance](#perf)
8. [Known issues and Breaking Changes](#knownissues)
9. [Contributing to ANGLE](#contribute)
10. [Any more questions?](#unanswered)

***

### <a name="whatisangle"></a>What is ANGLE?

ANGLE allows Windows users to seamlessly run OpenGL ES content by efficiently translating OpenGL ES API into DirectX 11 API calls.

The ms-master branch in this repository is maintained by Microsoft to support the use of ANGLE by Windows Store app developers. It contains:

* A copy of ANGLE that is regularly updated from the ANGLE master branch
* Recent changes made by Microsoft that have not yet been merged back to ANGLE master (our goal is to eventually merge everything, but if you want the latest and greatest Windows Store features, you will find them here first)
* Documentation and project templates focused on Windows Store app development
* Sample code and utilities such as DDS and WIC texture loaders
* This branch is the source for building the ANGLE binaries that we publish on NuGet

ANGLE fully supports these C++ app types:

* Universal Windows apps (Windows 10)
* Windows 8.1 and Windows Phone 8.1 apps
* Windows desktop applications

Experimental support for HoloLens is available in a dedicated branch [found here](https://github.com/Microsoft/angle/tree/ms-holographic-experimental).

***

### <a name="whatversions"></a>What versions of OpenGL ES does ANGLE support?

ANGLE supports different versions of OpenGL ES depending on the capabilities of the underlying hardware. 
In particular, the supported version depends on which 
[D3D Feature Levels](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476876%28v=vs.85%29.aspx) 
the hardware supports:

<table>
    <tr>
        <th>Hardware<br>Feature Levels</th>
        <th>Example devices</th>
        <th>What does ANGLE support?</th>
    </tr>
    <tr>
        <td>11_1<br>11_0<br>10_1<br>10_0<br></td>
        <td>Modern Desktop PCs<br>Surface Pros</td>
        <td>OpenGL ES 2.0<br> Parts of OpenGL ES 3.0</td>
    </tr>
    <tr>
        <td>9_3</td>
        <td>Windows Phones</td>
        <td>OpenGL ES 2.0 (except <a href=https://github.com/Microsoft/angle/wiki/Known-Issues>minor corner cases</a>)</td>
    </tr>
    <tr>
        <td>9_2<br>9_1</td>
        <td>Surface RT</td>
        <td>OpenGL ES 2.0 (via software emulation)</td>
    </tr>
    <tr>
        <td>None</td>
        <td>Raspberry Pi 2</td>
        <td>OpenGL ES 2.0 (via software emulation)</td>
    </tr>
</table>

***

### <a name="wheretoget"></a>Getting ANGLE

There are three ways to get ANGLE for Windows Store applications:
  1. Use [Visual Studio 2015's OpenGL ES template](http://blogs.msdn.com/b/vcblog/archive/2015/07/30/cross-platform-code-sharing-with-visual-c.aspx), targeting Windows (via ANGLE), iOS and Android
  2. Download compiled ANGLE binaries as a NuGet package. Instructions are available [here](http://github.com/Microsoft/angle/wiki/How-To-Use-the-ANGLE-NuGet-Package)
  3. Download and compile the ANGLE source code from this GitHub repository

Option 3 has also includes some additional Visual Studio app templates: 
* Learn more about installing our [Visual Studio templates](https://github.com/Microsoft/angle/wiki/Installing-Templates)!  
* Visit [this wiki page](https://github.com/Microsoft/angle/wiki/Choosing-a-Visual-Studio-template) for help with deciding which template (e.g. CoreWindow vs XAML) is most suitable for your app.

***

### <a name="requirements"></a>Requirements for using ANGLE

Windows 10 Development:
* [Visual Studio 2015 Community or higher](https://www.visualstudio.com/downloads/visual-studio-2015-downloads-vs.aspx)
* Windows 10 for local Windows development

Windows 8.1 and/or Windows Phone 8.1 Development:
* Visual Studio Community 2013 (Update 4), or higher/later.
* Windows 8.1 for local Windows development.

Classic Windows (Desktop) Development:
* Visual Studio 2015 Community or higher.

***

### <a name="quickstartfromsource"></a>Quick start from source

1. Clone or download ANGLE from our GitHub repository
2. Install our easy-to-use Visual Studio templates by running install.bat in the /templates/ directory of your copy of ANGLE, or follow [these manual steps](https://github.com/Microsoft/angle/wiki/Installing-Templates).
3. Open the appropriate ANGLE Visual Studio solution for your project, and build all flavors of it
4. In Visual Studio go "File -> New -> Project", create a new ANGLE application, and hit F5 to run it!

The Windows 10 Visual Studio solution for ANGLE is located here:
* /winrt/10/src/angle.sln

The Windows 8.1 Visual Studio solutions for ANGLE are located here:

* /winrt/8.1/windows/src/angle.sln
* /winrt/8.1/windowsphone/src/angle.sln

The Visual Studio solution for Windows desktop applications is located here:

* /src/angle.sln

***

### <a name="samplecode"></a>Sample code and tutorials

Initialization:
* [Choosing a Visual Studio template](https://github.com/Microsoft/angle/wiki/Choosing-a-Visual-Studio-template)
* [Initializing ANGLE on D3D11 Feature Level 9](https://github.com/Microsoft/angle/wiki/Initializing-ANGLE-on-D3D11-Feature-Level-9)

Imaging:
* [Loading compressed images into ANGLE (for example: DDS, BC, DXT, ETC)](https://github.com/Microsoft/angle/wiki/Loading-textures-from-dds-files)
* [Loading general image files into ANGLE (for example: JPEG, PNG, BMP)](https://github.com/Microsoft/angle/wiki/Loading-textures-from-image-files)

Debugging:
* Performing basic OpenGL ES graphics debugging with ANGLE (Coming soon!)
* Using Microsoft's Graphics Diagnostics (formerly PIX) with ANGLE (Coming soon!)

Performance:
* [Avoiding recompiling shaders by saving/restoring program binaries](https://github.com/Microsoft/angle/wiki/Caching-compiled-program-binaries)
* [Scaling your app to run at a different resolution on the device](https://github.com/Microsoft/angle/wiki/Scaling-your-app-to-run-at-different-resolution-on-the-device)
* [Gaining performance by using Instancing](https://github.com/Microsoft/angle/wiki/Using-Instancing)

Windows Store Application Certifcation:
* [Supporting the Windows Store Certification D3D Device Trim requirement](https://github.com/Microsoft/angle/wiki/Supporting-D3D-Device-Trim-requirement)

Interop between OpenGL ES code and DirectX code:
* [Using other DirectX content within ANGLE rendering, and vice-versa](https://github.com/Microsoft/angle/wiki/Interop-with-other-DirectX-code)

***

### <a name="perf"></a>Improve your ANGLE app's performance

Here is a list of [best practices for using ANGLE on Windows devices](https://github.com/Microsoft/angle/wiki/Getting-Good-Performance-From-ANGLE).

***

### <a name="knownissues"></a>Known issues and Breaking Changes

Here are the [known issues](https://github.com/Microsoft/angle/wiki/Known-Issues) with ANGLE, which we are either trying to fix or are unable to fix.

Here are the recent [breaking changes](https://github.com/Microsoft/angle/wiki/Breaking-Changes) that we have made, which might affect your app if you update to the latest version of ANGLE.

***

### <a name="contribute"></a>Contributing to ANGLE

If you wish to contribute to ANGLE, then please contribute to the [master version of ANGLE](https://chromium.googlesource.com/angle/angle). Your change can then be merged back into Microsoft/angle.

***

### <a name="unanswered"></a>Any more questions?

Please feel free to file an issue on this GitHub repository, or email any of the Microsoft contributors.