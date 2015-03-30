## Welcome to the MSOpenTech ANGLE wiki!

### Navigation

1. [What is ANGLE?](#whatisangle)
2. [Choosing a version of ANGLE](#whichversion)
3. [Where to begin with ms-master] (#beginangle)
4. [Sample code and tutorials](#samplecode)
5. [Improve your ANGLE app's performance](#perf)
6. [Known issues](#knownissues)
7. [Contributing to ANGLE](#contribute)
8. [Any more questions?](#unanswered)

***

### <a name="whatisangle"></a>What is ANGLE?

ANGLE allows Windows users to seamlessly run C++ OpenGL ES content, by translating OpenGL ES API into DirectX 11 API calls.

***

### <a name="whichversion"></a>Choosing a version of ANGLE

##### Targeting Windows 8.1 or Windows Phone 8.1?

Then you should choose our [ms-master branch of ANGLE](https://github.com/MSOpenTech/angle/tree/ms-master). 

ms-master contains performance improvements which include reduced CPU memory usage, better utilization of the GPU, runtime shader compilation and improved support for Feature Level 9_3 hardware.  This branch also includes a set of Visual Studio templates for creating universal application solutions that build for Windows and Windows Phone 8.1. ms-master is being actively developed on and is kept in sync with Google’s mainline ANGLE branch.

##### Targeting  Windows 8.0 or Windows Phone 8.0?

Then you should go to the [Win8.0 ANGLE repository](https://github.com/MSOpenTech/angle-win8.0).  

The Win8.0 repository contains versions of ANGLE specifically designed for the Windows 8 platform.  Bug fixes and some targeted improvements that can be shared from ms-master are occasionally applied.  This branch has limited Feature Level support and comes with some additional restrictions like a precompiled shader requirement and limited support for some OpenGL ES 2.0 features.

***

### <a name="beginangle"></a>Where to begin with ms-master

Go and install our [Visual Studio templates!](https://github.com/MSOpenTech/angle/tree/ms-master/templates) 

For help deciding which template (e.g. CoreWindow vs XAML) is most suitable for your app, visit [this wiki page](https://github.com/MSOpenTech/angle/wiki/Choosing-a-Visual-Studio-template).

***

### <a name="samplecode"></a>Sample code and tutorials

Initialization:
* [Choosing a Visual Studio template](https://github.com/MSOpenTech/angle/wiki/Choosing-a-Visual-Studio-template).
* [Initializing ANGLE on D3D11 Feature Level 9] (https://github.com/MSOpenTech/angle/wiki/Initializing-ANGLE-on-D3D11-Feature-Level-9)

Imaging:
* [Loading compressed images into ANGLE (for example: DDS, BC, DXT, ETC)] (https://github.com/MSOpenTech/angle/wiki/Loading-textures-from-dds-files)
* [Loading general image files into ANGLE (for example: JPEG, PNG, BMP)] (https://github.com/MSOpenTech/angle/wiki/Loading-textures-from-image-files)

Debugging:
* Performing basic OpenGL ES graphics debugging with ANGLE (TBC)
* Using Microsoft's Graphics Diagnostics (formerly PIX) with ANGLE (TBC)

Performance:
* [Avoiding recompiling shaders by saving/restoring program binaries] (https://github.com/MSOpenTech/angle/wiki/Caching-compiled-program-binaries)
* [Running your app at a lower resolution than the device] (https://github.com/MSOpenTech/angle/wiki/Running-your-app-at-a-lower-resolution-than-the-device)
* [Gaining performance by using Instancing] (https://github.com/MSOpenTech/angle/wiki/Using-Instancing)

***

### <a name="perf"></a>Improve your ANGLE app's performance

* [Best practices for using ANGLE on Windows devices](https://github.com/MSOpenTech/angle/wiki/Getting-Good-Performance-From-ANGLE)

***

### <a name="knownissues"></a>Known issues

* [Known Issues](https://github.com/MSOpenTech/angle/wiki/Known-Issues)

***

### <a name="contribute"></a>Contributing to ANGLE

If you wish to contribute to ANGLE, then please contribute to the [master version of ANGLE](https://code.google.com/p/angleproject/wiki/ContributingCode). Your change can then be merged back into MSOpenTech/ANGLE.

***

### <a name="unanswered"></a>Any more questions?

Please feel free to file an issue on this GitHub repository, or email any of the Microsoft contributors.