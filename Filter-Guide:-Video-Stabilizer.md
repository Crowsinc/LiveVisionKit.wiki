#### An ultra-fast video stabilizer used to smooth out camera motions in real time.

The video stabilizer analyses the change in scenery to estimate the motion of the camera and corrects it by moving each frame such that it is perceived to be smoother by the viewer. Necessarily, the frame must be cropped to allow it to move around without introducing any visible gaps in the video. The [FidelityFX Super Resolution 1.0](https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-FidelityFX-Super-Resolution-1.0) filter is intended to be used along side the stabilizer to bring the video back to full resolution after the crop is applied. For the stabilizer to do its job, the video content must be suitable for camera motion estimation. This is detailed in the **Best Practices** section. 

**Demonstration Videos:** https://youtu.be/pRuunKTxegI, https://youtu.be/se3dSCvFdXc

### Specifications
* **Development Status:** Mature, expect parameter tweaking and potential bug fixing.
* **Performance Impact:** High (>4ms)
* **Special Requirements:** 
    * Must have an OpenCL capable GPU.
    * Must be **created and applied** before the [FidelityFX Super Resolution 1.0](https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-FidelityFX-Super-Resolution-1.0) filter for scaling to work. 
    * Must be applied before any HUD elements (donations, subscriptions etc.)

### Settings
* **Smoothing Radius**: How many past and future frames to consider when calculating the smoothed camera motion. Unfortunately time travel doesn't exist yet so we must settle for introducing a video delay proportional to the radius. Higher values generally lead to smoother motion that is less reactive to camera movements. 

* **Stream Delay**: Displays the delay introduced to achieve the chosen smoothing radius. The delay scales with the frame rate, so switching from 60FPS to 30FPS will double the delay. 

* **Crop**: The percentage crop to apply to the video. The crop provides a hard limit on how much a frame can move to perform stabilization. Choosing a crop requires compromising between how much video resolution is lost and how large of a camera movement can be stabilized.

* **Motion Model**: The mathematical model used for camera motion estimation and smoothing. The choices are:
    * **Homography**: Allows unrestricted warping of the frame for accurate results. This should be used by default.
    * **Affine**: Restricted to only 4 degrees of freedom. Slightly faster and produces more realistic results in some scenarios. However is inadequate for most video and camera set ups. Ideal for removing vibrations from a stationary camera.  

* **Disable Stabilization**: Deactivates stabilization while retaining the specified crop and video delay. Used for seamlessly enabling and disabling stabilization without distracting viewers with the sudden application of the crop or pausing the video to reach the delay. Also useful for comparing the video with/without stabilization. 

* **Test Mode**: Aids in testing by drawing the following information to the screen:
    * **Frame Time**: The amount of time required to stabilize a single frame on your computer. To avoid stream lag, this number should be well below 16ms for a 60FPS stream and 33ms for a 30FPS stream. 
    * **Crop Rectangle**: Displays the specified crop region.
    * **Tracking Markers**: Shows the tracking markers used for camera motion estimation. Looks cool and useful for debugging problems.

### Best Practices
Not all environments are suitable for stabilization. The filter will stabilize with respect to the stream content which takes up the most screen space on the video and is detailed. For proper stabilization, you need to ensure that the landscape dominates the content of the video. Anything detailed which takes up at least ~1/3 of the video and moves independently of the camera can lead to improper stabilization. **The 'disable stabilization' setting exists so that stabilization may be seamlessly toggled on when the content is suitable and off when it isn't.** 

Anything moving in synchrony with the camera will become unstable after the camera motion is smoothed. This means your head, hands and shadow may become shaky when stabilization is used with a shoulder-mounted camera. 

The crop setting should be chosen so that the stabilizer can handle most of the expected motion in the video while minimizing the amount of content that is lost. A crop of 4% is enough for removing most vibrations, while a larger crop of 8-12% may be necessary to handle swaying motions caused by walking. Motions which cannot be stabilized with the given crop will appear as sudden jerks in a previously smooth video.
