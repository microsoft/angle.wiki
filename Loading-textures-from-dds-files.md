## Loading textures from DDS files

### DDS files
The DDS file format was introduced with DirectX as a way to efficiently load texture data. Though it was originally designed for DirectX, it can also be used in OpenGL.

#### Some benefits of DDS files
- Can contain compressed or uncompressed texture data
-- Compressed textures via DDS is a great way to reduce runtime memory usage.
- Can contain mipmap data
- Can contain cubemap data
- Can contain texture data that closely matches GPU formats which can result in faster loading times.

##### Compressed textures
Compressed textures take up less storage and RAM and render faster on GPUs that support them. All DirectX hardware supports using compressed textures.

The following compressed texture formats supported via the [GL_EXT_texture_compression_s3tc extension](https://www.opengl.org/registry/specs/EXT/texture_compression_s3tc.txt) that can be used with ANGLE are:
- GL_COMPRESSED_RGBA_S3TC_DXT1_EXT
- GL_COMPRESSED_RGBA_S3TC_DXT3_ANGLE
- GL_COMPRESSED_RGBA_S3TC_DXT5_ANGLE

OpenGL ES 2.0 provides a way to create textures from compressed data by using [glCompressedTexImage2D](https://www.khronos.org/opengles/sdk/docs/man/xhtml/glCompressedTexImage2D.xml). The application can load texture data, specify the corresponding format and create and manage the texture themselves.

#### Loading a DDS file
The [DirectX Tool Kit](https://directxtk.codeplex.com/) (DirectXTK) includes DDSTextureLoader, which is an easy-to-use helper for developers 
wanting to load DDS files into DirectX textures. We have created a version of this helper for Windows Store apps to use with ANGLE.

A sample demonstrating how to use DDSTextureLoader can be found in our [GitHub samples directory](https://github.com/MSOpenTech/angle/tree/ms-master/samples/angle/texture_loading_dds).

To use DDSTextureLoader in your own project, copy DDSTextureLoader.h and DDSTextureLoader.cpp from the samples directory and use it like this:

    HRESULT hr = S_OK;
    hr = DirectX::CreateDDSTextureFromFile(L"SomeTexture.dds", &mTexture);
    if (FAILED(hr))
    {
        // The DDS file failed to load. mTexture is not a valid texture.
    }

#### Vertically flipping textures

Due to coordinate system differences, 'CreateDDSTextureFromFile' by default will vertically flip image data before creating the resulting GL texture.
This is an unnecessary overhead which you can avoid by manually flipping the contents of your DDS files and setting CreateDDSTextureFromFile's optional 'verticalFlip' parameter to false.
