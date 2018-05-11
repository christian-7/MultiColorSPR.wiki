Select `Particles > 2D Averaging` from the SPARTAN menu.

![](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/averaging_gui.png)

### 2D Alignment parameters:


**1. imsize:** Image dimensions, assuming a squared image, in pixel. **Important:** Select an image size that is larger than the structure.

**2. zoomfactor:** Zoomed factor of the reconstructed image with respect to the raw data relative to raw data. 

**3. pixel size:** Pixel size in nm.

**4. photonpercount:** Photons per A/D count

**5. usfac:** Upsampling factor for the 2D alignment. Images will be registered to within 1/usfac of a pixel.

**6. angrange:** Angular range covert during the 2D alignment. 

**7. angstep:** Angle interval to cover angrange.

**8. n_iteration:** Number of alignment iterations.

### Guidelines: 

You should start to see good result from iteration 3.  The cross correlation converges
after 10 iterations usually.