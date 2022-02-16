#### An ultra-fast video stabiliser used to smooth out camera motions in real time.

Every frame, the video stabiliser analyses the change in scenery to estimate the motion of the camera. The frame is then corrected by moving it around such that the motion is perceived to be smoother by the viewer. Necessarily, the frame must be cropped to allow it to move around without introducing any visible gaps in the stream. The [FidelityFX Super Resolution 1.0](https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-FidelityFX-Super-Resolution-1.0) filter is intended to be used along side the stabiliser to bring the video back to full resolution. Additionally the stream content must be suitable for camera motion estimation. This is detailed in the **Best Practices** section. 

### Specifications
* **Performance Impact:** High (>5ms)
* **Special Requirements:** 
    * Must have an OpenCL capable GPU.
    * Must be created before the [FidelityFX Super Resolution 1.0](https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-FidelityFX-Super-Resolution-1.0) filter for scaling to work. 

### Settings
* **Smoothing Radius**: How many past and future frames to consider for calculating the smoothed motion. Unfortunately time travel doesn't exist yet, so we must settle for introducing a frame delay to the stream. Higher values lead to smoother motion, but 



### Best Practices


