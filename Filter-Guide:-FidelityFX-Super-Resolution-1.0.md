**A port of AMD's FidelityFX Super Resolution 1.0 (FSR) filter.**

This filter uses AMD's FidelityFX Super Resolution 1.0 technology to provide a high performance video scaling solution that is on the same level as Lanczos, while being less susceptible to ringing artifacts. The [FidelityFX Contrast Adaptive Sharpening](https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-FidelityFX-Contrast-Adaptive-Sharpening) filter should be applied afterwards for an additional quality boost.

### Specifications
* **Performance Impact:** Low (<1ms)
* **Special Requirements:** 
    * Should be applied before [FidelityFX Contrast Adaptive Sharpening](https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-FidelityFX-Contrast-Adaptive-Sharpening).
    * Should be applied after color correction and any de-noising.

### Settings
* **Output Size**: The desired resolution that the filter will scale to.

### Best Practices
When scaling a video to the base resolution of the stream, the filter can be directly configured to always match the canvas size. The scaling automatically turns off when unnecessary, so there is no need to manually disable the filter.