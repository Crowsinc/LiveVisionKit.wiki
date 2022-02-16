#### An ultra-fast video stabiliser used to smooth out camera motions in real time.

Every frame, the video stabiliser analyses the change in scenery to estimate the motion of the camera. The frame is then corrected by moving it to such that the camera motion is perceived to be smoother by the viewer. Necessarily, the frame must be cropped to allow it to move around without introducing any visible gaps in the stream. The [FidelityFX Super Resolution 1.0](https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-FidelityFX-Super-Resolution-1.0) filter is intended to be used along side the stabiliser to bring the video back to full resolution. Additionally the stream content must be suitable for camera motion estimation. This is detailed in the **Best Practices** section. 

**Demonstration Video:** Coming soon...

### Specifications
* **Performance Impact:** High (>5ms)
* **Special Requirements:** 
    * Must have an OpenCL capable GPU.
    * Must be created before the [FidelityFX Super Resolution 1.0](https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-FidelityFX-Super-Resolution-1.0) filter for scaling to work. 

### Settings
* **Smoothing Radius**: How many past and future frames to consider when calculating the smoothed camera motion. Unfortunately time travel doesn't exist yet so we must settle for introducing a stream delay proportional to the radius. Higher values generally lead to smoother motion that is less reactive to quick camera movements. 

* **Stream Delay**: Displays the stream delay, in milliseconds, required to achieve the chosen **smoothing radius**. The delay scales with the stream frame rate, so switching from 60FPS to 30FPS will double the delay. 

* **Crop**: The percentage crop to apply to the stream. The crop limits how much a frame can move to perform stabilisation. Choosing a crop requires compromising between how much video resolution is lost and how large of a camera movement can be stabilised.

* **Motion Model**: The mathematical model used for camera motion estimation and smoothing. The choices are:
    * **Homography**: Allows unrestricted warping of the frame for accurate results.
    * **Affine**: Restricted to only 6 degrees of freedom. Slightly faster and produces more convincing results in some scenarios. However is inadequate for most streams and camera set ups. Works well when removing vibrations from a stationary camera.  

* **Disable Stabilisation**: Deactivates stabilisation while retaining the specified crop and stream delay. Used for seamlessly enabling and disabling stabilisation without distracting viewers by suddenly applying the crop or pausing the stream to reach the necessary stream delay. Also useful for comparing the stream with/without stabilisation. 

### Best Practices


