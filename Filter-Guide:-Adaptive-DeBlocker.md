**A lightweight de-noising filter purpose built to lessen H.264 blocking artifacts.**

An H.264 encoder operates on a grid of 16x16 pixels called macroblocks. When the bitrate is insufficient, their boundaries become visible and a distracting grid pattern (blocking artifact) appears on your stream. IRL backpacks make use of variable bitrate encoding which allocates more 'bitrate' to more complex parts of the scenery by pulling it out of low detail macroblocks. This results in grid patterns often appearing in flat colored parts of the stream such as the sky. The adaptive deblocker aims to make blocking artifacts less noticeable by smoothing out low detail macroblocks while avoiding all detailed areas.

**Demonstration Video:** Coming soon...

### Specifications
* **Performance Impact:** Medium (>3ms)
* **Special Requirements:** 
    * Must have an OpenCL capable GPU.
    * Must be applied before HUD elements (donations, subscriptions etc.)

### Settings
* **Strength**: The strength determines the threshold between low and high detailed parts of the scene. A higher strength allows the filter to handle more significant blocking artifacts but may lead to unintentional blurring of less prominent scenery such as far away bushes. 

* **Test Mode**: Aids in testing by drawing the following information to the screen:
    * **Frame Time**: The amount of time required to filter a single frame on your computer. To avoid stream lag, this number should be well below 16ms for a 60FPS stream and 33ms for a 30FPS stream. 
    * **Low Detail Selection**: The low detail regions selected for smoothing. This lets you observe how the choice of strength affects your stream. 

### Best Practices
The adaptive deblocker is intended to be ran at a strength of 1. Which provides a good compromise between deblocking performance and retaining as much detail as possible. The higher strengths may lead to unintentional blurring of less prominent scenery, so should ideally only be used when the blocking artifacts are extensive across the entire frame. Some people may find that their skin is classified as low detail by the filter, especially at higher strengths. This can lead to a skin beautification effect which may not be desirable.   

When the camera is moved, blocking artifacts can have very abrupt frame-to-frame color changes. The adaptive deblocker cannot currently lessen this effect so it will persist in the stream despite the removal of the blocking artifacts. 