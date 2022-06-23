*This page will be filled out properly as the project matures and more is known about how people want to use LiveVisionKit.*

**Please check out the filter guides and consider the following points for now:**

* The LiveVisionKit hybrid video/effect filters will not show up if your system does not support OpenCL. You can verify this by looking at the LiveVisionKit initialization message in the OBS logs.

* The LiveVisionKit hybrid video/effect filters will not show up as effect filters on Linux, or if your Windows system does not support DirectX11-OpenCL interop. You can verify this by looking at the LiveVisionKit initialization message in the OBS logs.

* Placing the LiveVisionKit hybrid video/effect filters directly after each other will substantially increase overall performance. 

* The ideal filter order is:
    * Adaptive DeBlocker
    * Lens Correction
    * Video Stabilizer
    * AMD FSR 1.0 Video Scaler
    * AMD FidelityFX Sharpening

* When setting up the filters, it is up to you to monitor the OBS stats page and make sure the average frame render time stays well below 16ms for 60FPS and 33ms for 30FPS to avoid skipping frames.

* If filter performance is very inconsistent, ensure you are running OBS as an administrator with a high process priority. You may also want to configure your GPU to prefer a maximum performance power management mode for OBS. However please consider the consequences of doing so, I am not responsible for any damage you cause to your computer. 

