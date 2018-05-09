The module _drift correction_ has two functions in SPARTAN. First, it corrects the sample drift and second it performs a rigid translation to match fiducial positions detected in both datasets. Sample drift is a common problem in SMLM due to the typical acquisition times of many minutes. Here we use gold fiducials that do not bleach and are visible in both detection channels to measure and correct the sample drift.  

Select `Drift correction` from the SPARTAN menu

![](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/drift_correct.png)

1. Open both localization files 

   **Important**: Keep the channel ordering as previously during image registration. 

2. Load and apply the LWM transformation to channel 2 localizations

3. Select fiducials one after the other by drawing a region around them using the mouse. When finished, close the window.  

This function will render the sum of both images. The pixel size is chosen high (default 600 nm) to allow fiducials from both channels to fall into the same pixel. This will increase the contrast of fiducials appearing in both channels. 

The bead trajectories in each chosen ROI will now be displayed to allow visual inspection. 

4. Select good fiducial trajectories. We recommend using only complete trajectories without gaps and with a low amount of noise that can be well isolated. 

The selected beads are now averaged and the resulting averaged trajectories are displayed.

5. Spline fit the averaged fiducial trajectories. During this step, the averaged drift trajectories are fitted using a spline function with the following input parameters: 

   - _Number of bins_: The averaged curve is binned to smooth short temporal fluctuations. 
   - _Filter radius_: Select the radius around the center of the trajectory to remove noise localizations. 
   - _Smoothing factor_: Spline smoothing factor.  
   - _Start frame_: We often observe a jump at the beginning of the acquisition due to for example the opening of a mechanical shutter. The part of the trajectory can be excluded. 


![](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/DC_explain.png)

6. Finally, the drift corrected fiducial positions are matched using a rigid translation.

7. Save drift corrected localization files



 