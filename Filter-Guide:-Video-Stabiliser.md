#### An ultra-fast video stabiliser used to smooth out camera motions in real time.

Every frame, the video stabiliser analyses the change in scenery to estimate the motion of the camera. The frame is then corrected by moving it so the camera motion is perceived to be smoother by the viewer. Necessarily, the frame must be cropped to allow it to move around without introducing any visible gaps in the stream. The [FidelityFX Super Resolution 1.0](https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-FidelityFX-Super-Resolution-1.0) filter is intended to be used along side the stabiliser to bring the video back to full resolution after the crop is applied. For the stabiliser to do its job the stream content must be suitable for camera motion estimation. This is detailed in the **Best Practices** section. 

**Demonstration Videos:** https://youtu.be/pRuunKTxegI, https://youtu.be/se3dSCvFdXc

### Specifications
* **Performance Impact:** High (>5ms)
* **Special Requirements:** 
    * Must have an OpenCL capable GPU.
    * Must be **created and applied** before the [FidelityFX Super Resolution 1.0](https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-FidelityFX-Super-Resolution-1.0) filter for scaling to work. 
    * Must be applied before HUD elements (donations, subscriptions etc.)

### Settings
* **Smoothing Radius**: How many past and future frames to consider when calculating the smoothed camera motion. Unfortunately time travel doesn't exist yet so we must settle for introducing a stream delay proportional to the radius. Higher values generally lead to smoother motion that is less reactive to camera movements. 

* **Stream Delay**: Displays the stream delay required to achieve the chosen smoothing radius. The delay scales with the stream frame rate, so switching from 60FPS to 30FPS will double the delay. 

* **Crop**: The percentage crop to apply to the stream. The crop provides a hard limit on how much a frame can move to perform stabilisation. Choosing a crop requires compromising between how much video resolution is lost and how large of a camera movement can be stabilised.

* **Motion Model**: The mathematical model used for camera motion estimation and smoothing. The choices are:
    * **Homography**: Allows unrestricted warping of the frame for accurate results. This should be used by default.
    * **Affine**: Restricted to only 4 degrees of freedom. Slightly faster and produces more realistic results in some scenarios. However is inadequate for most streams and camera set ups. Works well when removing vibrations from a stationary camera.  

* **Disable Stabilisation**: Deactivates stabilisation while retaining the specified crop and stream delay. Used for seamlessly enabling and disabling stabilisation without distracting viewers with a sudden application of the crop or pausing the stream to reach the stream delay. Also useful for comparing the stream with/without stabilisation. 

* **Test Mode**: Aids in testing by drawing the following information to the screen:
    * **Frame Time**: The amount of time required to stabilise a single frame on your computer. To avoid stream lag, this number should be well below 16ms for a 60FPS stream and 33ms for a 30FPS stream. 
    * **Crop Rectangle**: Indicates the resulting visible region after applying the specified crop.
    * **Tracking Markers**: Shows the tracking markers used for camera motion estimation. Looks cool and useful for debugging problems.

### Best Practices
Not all streaming environments are suitable for stabilisation. For camera motion estimation to be accurate, the stream must primarily consist of detailed scenery whose motion within the video is the direct result of camera movement. Visually large mirrors, objects, vehicles, animals, and people which move independently of the camera can confuse the filter; leading to undesirable jerky motion. **As a rule of thumb, stabilising the camera is equivalent to stabilising the scenery, so you want the scenery to dominate the content of the stream. The 'disable stabilisation' setting exists so that stabilisation may be seamlessly toggled on when the content is suitable and off when it isn't.** 

When streaming from a mounted camera you should keep in mind that objects moving in synchrony with the camera will become unstabilised after the camera motion is smoothed. This means your head, hands and shadow may become shaky when stabilisation is used with a shoulder-mounted camera. 

The crop setting should be chosen so that the stabiliser can handle most of the expected motion in the stream while minimising the amount video content that is lost. A crop of 4% is enough for removing most vibrations, while a larger crop of 8-12% may be necessary to handle swaying motions caused by walking. Motions which cannot be stabilised with the given crop will appear as sudden jerks in a previously smooth stream.
