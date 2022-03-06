**A tool for creation camera calibration profiles to use in other filters.**

This tool uses a calibration pattern to facilitate the creation of calibration profiles for use in camera/lens specific filters, such as the [Lens Correction](https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-Lens-Correction) filter. Check out the **Instructions** section for instructions.

### Specifications
* **Development Status:** Experimental; it works, but is subject to changes/reworks.
* **Performance Impact:** N/A
* **Special Requirements:**
    * Must have an OpenCL capable GPU.
    * Should be used on raw, unaltered video from the desired camera and lens combo.
    * You need a black and white printer for the calibration pattern.

### Settings
* **Profile Name:** The chosen name of the new or existing calibration profile which will be created or replaced.

* **Square Size:** The side length, in millimeters, of the black squares in the calibration pattern. 

* **Capture Frame:** Advances the calibration process by capturing the current frame. Once all frames are captured, it is used to generate the calibration profile instead. 

* **Reset:** Resets the calibration progress, starting a new calibration. 

### Instructions
**We recommended reading all instructions before attempting.**

1. Download and print the [calibration pattern](https://github.com/opencv/opencv/blob/4.x/doc/pattern.png) on white paper. Then use clear tape on the corners to adhere it flat to a white rigid surface such as a door within a brightly lit area. You should also measure the side length of the black squares in millimeters. If no scaling was applied during printing, they *should* be 24mm long.

2. Set up OBS so that the calibration tool filter can be applied to raw, unaltered video taken by the camera and lens combo being calibrated. We recommend recording a video, and then loading it into OBS through the VLC Video Source with the calibration tool applied. You may also do it with a live video feed, but you may need two people, one to control the camera and one to control the calibration tool. The calibration tool will overlay some information on the video which informs you on the calibration status and progress.

3. Fill in the desired name of the calibration profile, and the measured square side length in millimeters.  

4. Stream/Record a video that replicates this **example video**. That is, with the calibration pattern straight ahead and then at 45 degrees left, right, up and down. Pan the camera such that the full calibration pattern appears in focus at the center and corners of the frame. For each of the 25 positions, press the Capture Frame button. If the capture was successful, the 'Captures Remaining' overlay will count down, and the corners of the pattern squares will be marked briefly. If the frame capture does not succeed, please try again, matching the conditions of the example video as much as possible. You may restart at any time with the Reset button. This **video** shows the example video with the frame captures being performed.

5. After all 25 positions are successfully captured, the Capture Frame button will become a Calibrate button which can be pressed to finalize the calibration. After calibration is complete, the status should be....











