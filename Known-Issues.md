### Limitations of D3D11 Feature Level 9_3 (e.g. Windows Phone devices)
_These are things that we can't ever fix on 9_3._

#####GL_MAX_VARYING_VECTORS = 7
 - For full OpenGL ES conformance, GL_MAX_VARYING_VECTORS should be >= 8.
 - We can only support 7 on D3D11 Feature Level 9_3.

#####gl_FrontFace isn’t supported in fragment shaders
 - Unfortunately it has no equivalent on D3D11 Feature Level 9.

#####Vertex Texture Fetch isn’t supported
 - This isn’t required for full OpenGL ES 2.0 conformance.
 - It’s not supported on iOS’s OpenGL ES 2.0 implementation either.
 
***
 
### Known issues on D3D11 Feature Level 9_3
_These are things that we are trying to fix on 9_3._

#####glCopyTexImage2D has some known corner-case issues
 - We are working on a fix for these.

#####GL_ALPHA8_EXT doesn't support mipmaps
 - We are working on a fix for this.

***
 
### Other known issues

None!

If you experience other issues with ANGLE in the Windows Store, then please file a [GitHub issue here](https://github.com/MSOpenTech/angle/issues).