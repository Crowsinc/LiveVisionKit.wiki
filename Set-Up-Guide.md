*This page will be filled out properly as the project matures and more is known about how people want to use LiveVisionKit.*

**Please check out the filter guides and consider the following points for now:**

* The LiveVisionKit video filters will not show up if your system does not support OpenCL. 

* The ideal filter order is:
    * Adaptive DeBlocker
    * Lens Correction
    * Video Stabilizer
    * FidelityFX Super Resolution 1.0
    * FidelityFX Contrast Adaptive Sharpening
  
* The FidelityFX Super Resolution 1.0 filter must be **created** after the Video Stabilizer for the scaling to work. This is an unfortunate quirk of how the stabilizer currently applies its crop. Moving the FidelityFX Super Resolution 1.0 filter may also break the scaling, forcing you to re-create the filter. 

* LiveVisionKit filters are optimized to run smoothly on an RTX2070 Super. At least an RTX2060 or equivalent is recommended for running the video filters. When setting up the filters, it is up to you to monitor the OBS stats page and make sure the average frame render time stays below 16ms for 60FPS and 33ms for 30FPS to avoid skipping frames.

* Placing the LiveVisionKit video filters directly after each other will substantially increase overall performance. 