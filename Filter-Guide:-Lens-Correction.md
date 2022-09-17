**A camera lens correcting filter for removing lens distortion.**

Almost all camera lens contain some optical distortion that often leads to squishing or stretching of scenery near the center and edges of the frame. This filter aims to correct this distortion, resulting in more realistic video.

### Specifications
* **Filter Type:** Video or effects filter
* **HDR Support:** No
* **Performance Impact:** Low (<1ms)
* **Special Requirements:**
    * Must have an OpenCL capable GPU.
    * Must be on Windows 10/11 to use as effects filter.
    * Must perform camera calibration with the [Calibration Tool](https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-Calibration-Tool).
    * Must be applied before HUD elements (donations, subscriptions etc.)

### Settings
* **Calibration Profile:** The calibration profile for the camera and lens combo in use, created with the [Calibration Tool](https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-Calibration-Tool).
* **Correct Lens Distortion:** Enables the correction of lens distortion.

### Best Practices
The filter should be applied to video under the same conditions used for creating the calibration profile. In practice, this means that the same camera, lens and resolution (no crop etc.) must be used.

