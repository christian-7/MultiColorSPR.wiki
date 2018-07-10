2D particle alignment and averaging is a powerful tool to increase the contrast (i.e. the signal to noise) of a labelled structure as many of those suffer from heterogeneous labelling, a common caveat in fluorescence microscopy. Please see our recent [review](https://www.sciencedirect.com/science/article/pii/S0959440X18300022) and publications mentioned therein for a broader introduction into 2D particle averaging.

The 2D particle alignment routine implemented into SPARTAN was developed by Xiaoyu Shi and [Bo Huang](http://huanglab.ucsf.edu/). 
> Shi, Xiaoyu, et al. "Super-resolution microscopy reveals that disruption of ciliary transition-zone architecture causes Joubert syndrome." Nature Cell Biology Volume 19, 1178–1188 (2017).

Select `Particles > 2D Averaging` from the SPARTAN menu.

![](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/averaging_gui.png)

 1. Load the input data and, if it is a two-color dataset, select the reference channel. The second channel will be aligned according to the alignment channel.

 2. Set the 2D alignment parameters:

**1. imsize:** Image dimensions, assuming a squared image, in pixel. **Important:** Select an image size that is larger than the structure.
**2. zoomfactor:** Zoomed factor of the reconstructed image relative to the raw data. 
**3. pixel size:** Pixel size in nm.
**4. photonpercount:** Photons per A/D count.
**5. usfac:** Upsampling factor for the 2D alignment. Images will be registered to within 1/usfac of a pixel.
**6. angrange:** Angular range covert during the 2D alignment. 
**7. angstep:** Angle interval to cover angrange.
**8. n_iteration:** Number of alignment iterations.

3. Run the alignment. The progress will be displayed in the Matlab main command window.
4. After the alignment is finished, it will display the resulting images.
5. Save aligned images and/or localization maps.

