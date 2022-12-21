This page outlines instructions and options for compiling and installing LiveVisionKit using the provided CMake systems. Basic development and CMake knowledge is assumed for all instructions, feel free to reach out for support if necessary. 

## Requirements
* CMake 3.21 or greater.
* A modern C++ 20 compiler.
* Visual Studio 2019 (Windows Only)

## Build Instructions
### Windows
1. Download the latest [OpenCV Windows binaries](https://github.com/opencv/opencv/releases) by using the self-extracting executable (e.g. opencv-4.6.0-vc14_vc15.exe). Alternatively, you may build OpenCV yourself to get more control over its configuration options. Please ensure your build meets the [OpenCV Specifications](#opencv-specifications) outlined above.

2. **If building the OBS-Studio plugin**: follow the automatic build [instructions](https://github.com/obsproject/obs-studio/wiki/build-instructions-for-windows) for OBS-Studio, then install the compiled binaries to the build folder. Example PowerShell commands are provided below for a typical build procedure:
```
git clone --recursive https://github.com/obsproject/obs-studio.git
cd obs-studio

.\CI\build-windows.ps1 -BuildConfiguration RelWithDebInfo
cmake --install .\build64\ --prefix .\build64\install\ --config RelWithDebInfo
```

3. Clone the LiveVisionKit project and configure the CMake build using the options specified in the [CMake Options](#cmake-options) section. Example PowerShell commands are provided below for a typical build procedure. Make sure to substitute your own OpenCV and OBS-Studio paths. 
```
git clone https://github.com/Crowsinc/LiveVisionKit.git
cd .\LiveVisionKit\

mkdir build; cd .\build\
cmake -D OPENCV_BUILD_PATH="<your opencv directory>/build" -D OBS_BUILD_PATH="<your obs-studio directory>/build64" -D OBS_PLUGIN_AUTO_INSTALL=ON ..
```

4. Open the `LiveVisionKit.sln` Visual Studio solution that was generated in the build folder. Pick your desired compilation configuration (e.g. Debug, Release, etc.) and run the `ALL_BUILD` CMakeTarget to compile LiveVisionKit and all enabled modules.

5. Run the `INSTALL` CMakeTarget to generate installation packages in `<build folder>/Install/Releases`. If the `OBS_AUTO_INSTALL` option is set, the built OBS plugin will be automatically installed to all configured locations. Note that not all install packages are generated on debug builds. 

### Linux (Generic)
...


## CMake Options
* ...
* ...

## OpenCV Specifications
**Mandatory Options**:
* BUILD_opencv_core
* BUILD_opencv_calib3d
* BUILD_opencv_features2d
* BUILD_opencv_flann
* BUILD_opencv_imgproc
* BUILD_opencv_video
* BUILD_opencv_videoio (**For Video Processor**)
* BUILD_opencv_highgui (**For Video Processor**)
* BUILD_opencv_world (**Windows Only**)
* WITH_OPENCL

**Recommended Options**:
* WITH_OPENGL (**Linux Only, For OBS Plugin**)
* WITH_DIRECTX (**Windows Only, For OBS Plugin**)
* WITH_OPENCL_D3D11_NV (**Windows Only, For OBS Plugin**)