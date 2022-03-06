**A tool for creation camera calibration profiles to use in other filters.**

This tool uses video of a (calibration pattern)[https://github.com/opencv/opencv/blob/4.x/doc/pattern.png] to facilitate the creation of calibration profiles for use in camera/lens specific filters; such as the (Lens Correction)[https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-Lens-Correction] filter. Check out the **Best Practices** section for instructions.

### Specifications
* **Development Status:** Experimental; it works, but is subject to changes/reworks.
* **Performance Impact:** N/A
* **Special Requirements:**
    * Must have an OpenCL capable GPU.
    * Should be used on raw, unaltered video from the desired camera and lens combo.

### Settings
* **Profile Name:** The chosen name of the new or existing calibration profile which will be created or replaced.

* **Square Size:** The side length, in millimeters, of the black squares in the calibration pattern. 

* **Capture Frame:** Advances the calibration process by capturing the current frame. Once all frames are captured, it is used to generate the calibration profile instead. 

* **Reset:** Resets the calibration progress, starting a new calibration. 

### Best Practices





