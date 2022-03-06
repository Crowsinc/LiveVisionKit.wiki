**A port of AMD's FidelityFX Contrast Adaptive Sharpening (CAS) filter.**

This filter uses AMD's FidelityFX CAS technology to sharpen blurry edges and give your stream a higher quality look at little to no cost. Sharpening is performed adaptively to ensure it never over-sharpens the image, as is typical of many sharpening filters. 

### Specifications
* **Development Status:** Final; expect only bug fixing.
* **Performance Impact:** Low (<1ms)
* **Special Requirements:** 
    * Should be applied after [FidelityFX Super Resolution 1.0](https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-FidelityFX-Super-Resolution-1.0).

### Settings
* **Sharpness**: The amount of adaptive sharpening to perform. Higher values lead to more sharpening.

### Best Practices
AMD have done a phenomenal job at making sure FidelityFX CAS only sharpens parts of the image which actually need it. So you can safely leave the sharpness somewhere between 0.8-1.0 for all video content.