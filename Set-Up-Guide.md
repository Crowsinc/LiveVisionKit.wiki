*This page will be filled out properly as the project matures and more is known about how people want to use LiveVisionKit.*

**Please check out the filter guides and consider the following points for now:**

* The LiveVisionKit video filters will not show up if your system does not support OpenCL. 

* The ideal filter order is:
    * Adaptive DeBlocker
    * Lens Correction
    * Video Stabilizer
    * FidelityFX Super Resolution 1.0
    * FidelityFX Contrast Adaptive Sharpening
  
* If the FidelityFX Super Resolution 1.0 filter is created before the the Video Stabilizer, the stabilizer's crop will be occur after the scaling and the crop will persist. Moving the stabilization filter all the way to the top, then back down to its intended position will fix the issue. This is an unfortunate quirk of how the stabilizer currently applies its crop.

* LiveVisionKit filters are optimized to run smoothly on an RTX2070 Super. At least an RTX2060 or equivalent is recommended for running the video filters. When setting up the filters, it is up to you to monitor the OBS stats page and make sure the average frame render time stays below 16ms for 60FPS and 33ms for 30FPS to avoid skipping frames.

* Placing the LiveVisionKit video filters directly after each other will substantially increase overall performance. 