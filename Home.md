## Welcome to the MSOpenTech ANGLE wiki!

### Navigation

1. [Where to begin with ms-master](#beginangle)
2. [Sample code and tutorials](#samplecode)
3. [Improve your ANGLE app's performance](#perf)
4. [Known issues and Breaking Changes](#knownissues)
5. [Contributing to ANGLE](#contribute)
6. [Any more questions?](#unanswered)

***

### <a name="beginangle"></a>Where to begin with ms-master

There are two ways to get started with using ANGLE in your Visual Studio project.

1. Get compiled ANGLE binaries as a [NuGet package](http://github.com/MSOpenTech/angle/wiki/How-To-Use-the-ANGLE-NuGet-Package)
2. Download and compile the ANGLE source code (see below)

Visual Studio project templates are only available with option 2.  
* Learn more about installing our [Visual Studio templates](https://github.com/MSOpenTech/angle/wiki/Installing-Templates)!  
* Visit [this wiki page](https://github.com/MSOpenTech/angle/wiki/Choosing-a-Visual-Studio-template) for help with deciding which template (e.g. CoreWindow vs XAML) is most suitable for your app.

***

### <a name="samplecode"></a>Sample code and tutorials

Initialization:
* [Choosing a Visual Studio template](https://github.com/MSOpenTech/angle/wiki/Choosing-a-Visual-Studio-template)
* [Initializing ANGLE on D3D11 Feature Level 9](https://github.com/MSOpenTech/angle/wiki/Initializing-ANGLE-on-D3D11-Feature-Level-9)

Imaging:
* [Loading compressed images into ANGLE (for example: DDS, BC, DXT, ETC)](https://github.com/MSOpenTech/angle/wiki/Loading-textures-from-dds-files)
* [Loading general image files into ANGLE (for example: JPEG, PNG, BMP)](https://github.com/MSOpenTech/angle/wiki/Loading-textures-from-image-files)

Debugging:
* Performing basic OpenGL ES graphics debugging with ANGLE (Coming soon!)
* Using Microsoft's Graphics Diagnostics (formerly PIX) with ANGLE (Coming soon!)

Performance:
* [Avoiding recompiling shaders by saving/restoring program binaries](https://github.com/MSOpenTech/angle/wiki/Caching-compiled-program-binaries)
* [Scaling your app to run at a different resolution on the device](https://github.com/MSOpenTech/angle/wiki/Scaling-your-app-to-run-at-different-resolution-on-the-device)
* [Gaining performance by using Instancing](https://github.com/MSOpenTech/angle/wiki/Using-Instancing)

Windows Store Application Certifcation:
* [Supporting the Windows Store Certification D3D Device Trim requirement](https://github.com/MSOpenTech/angle/wiki/Supporting-D3D-Device-Trim-requirement)

***

### <a name="perf"></a>Improve your ANGLE app's performance

Here is a list of [best practices for using ANGLE on Windows devices](https://github.com/MSOpenTech/angle/wiki/Getting-Good-Performance-From-ANGLE).

***

### <a name="knownissues"></a>Known issues and Breaking Changes

Here are the [known issues](https://github.com/MSOpenTech/angle/wiki/Known-Issues) with ANGLE, which we are either trying to fix or are unable to fix.

Here are the recent [breaking changes](https://github.com/MSOpenTech/angle/wiki/Breaking-Changes) that we have made, which might affect your app if you update to the latest version of ANGLE.

***

### <a name="contribute"></a>Contributing to ANGLE

If you wish to contribute to ANGLE, then please contribute to the [master version of ANGLE](https://code.google.com/p/angleproject/wiki/ContributingCode). Your change can then be merged back into MSOpenTech/ANGLE.

***

### <a name="unanswered"></a>Any more questions?

Please feel free to file an issue on this GitHub repository, or email any of the Microsoft contributors.