Select `Drift correction` from the SPARTAN menu

![](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/drift_correct.png)

1. Open both localization files 

   **Important**: Keep the channel ordering as previously during image registration. 

2. Load and apply LWM transformation to channel 2

3. Select the fiducials. Select the fiducials one after the other using the mouse. When finished, close the window.  

This function will render the sum of both images. The pixel size is chosen high (default 600 nm) to allow fiducials from both channels to fall into the same pixel. This will increase the contrast of fiducials appearing in both channels. 

The bead trajectories in each chosen FOV will be displayed to allow selection. 

4. Select bead trajectories. 

The selected beads are now averaged and the resulting averaged trajectories are displayed.

5. Spline fit the averaged fiducial trajectories. 

   - Number of bins: 
   - Filter radius:
   - smoothing factor: 
   - start frame:

6. Compare the fiducial centers after spline fit correction

![](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/DC_explain.png)

7. Save drift corrected localization files



 