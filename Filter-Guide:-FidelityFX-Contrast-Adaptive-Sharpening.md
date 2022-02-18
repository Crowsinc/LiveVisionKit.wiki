**A port of AMD's FidelityFX Contrast Adaptive Sharpening (CAS) shader.**

This filter uses AMD's FidelityFX CAS technology to sharpen blurry edges and give your stream a higher quality look at little to no cost. Sharpening is performed adaptively to ensure it does not over-sharpen the image, as is typical of many sharpening filters. 

### Specifications
* **Performance Impact:** Low (<1ms)
* **Special Requirements:** 
    * Should be applied after [FidelityFX Super Resolution 1.0](https://github.com/Crowsinc/LiveVisionKit/wiki/Filter-Guide:-FidelityFX-Super-Resolution-1.0).

### Settings
* **Sharpeness**: The amount of adaptive sharpening to perform. Higher values lead to more sharpening.

### Best Practices
AMD have done a phenomenal job at making sure FidelityFX CAS only sharpens parts of the image which actually need it. You can safely set the sharpness somewhere between 0.8-1.0 for all stream content and let it do its job.