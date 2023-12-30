**Please note that you need a powerful OpenCL capable graphics card to run LiveVisionKit at 60FPS or over.**

## Recommended Minimum System Requirements
| Hardware    | Specification |
| ----------- | ----------- |
| CPU         | Intel 6th Gen Core i5, AMD Ryzen 3000 Series, or better |
| RAM         | At least 8GB |
| GPU         | Nvidia RTX 2060, AMD RX 5600XT, or better |
| GPU VRAM    | At least 4GB |

## Windows 10/11
1. Download and extract the latest Windows zip file from the [releases](https://github.com/Crowsinc/LiveVisionKit/releases) page. 

2. The extracted folder is already in the OBS Studio folder structure. Copy the ``obs-studio`` folder to the OBS Studio install location and overwrite the existing folder to insert the LiveVisionKit files. By default this will be ``C:\Program Files\``.

3. LiveVisionKit is now installed and will be available on the next launch of OBS Studio.


**NOTE:** If the library fails to load, you may need to install the latest [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170). 

## Linux

1. LiveVisionKit requires OpenCL, please make sure you have the OpenCL drivers installed for your system. 

2. Download and extract the latest Linux zip file from the [releases](https://github.com/Crowsinc/LiveVisionKit/releases) page.

3. The extracted folder is already in the OBS Studio folder structure. Copy the ``obs-studio`` folder to the OBS Studio install location and overwrite the existing folder to insert the LiveVisionKit files. By default this will be ``~/.config/`` however some package managers may install to their own private locations which you will need to find.

4. LiveVisionKit is now installed and will be available on the next launch of OBS Studio.

