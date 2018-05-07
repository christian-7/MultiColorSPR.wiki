This function corrects image aberrations differently affecting SMLM datasets taken in separate fluorescence emission channels. The correction procedure is divided into two steps, first local wheighted mean transformation is calculated from two images showing fluorescent beads in both respective emission channel. 
Important: Take images  

Select `Image Registration` from the SPARTAN menu

![](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/Transformation_empty.png)

1. Open the reference images ([example data](https://github.com/christian-7/MultiColorSPR/tree/master/example_data)) taken in both emission channels 

The two images are shown in the center display area. 

2. Select the approximate particle diameter and apply band pass filtet. The image display will be updated accordingly.
3. Localize the particles (filter by selecting a brightness and diameter threshold for both channels). This will start a two-step localization routine. First particle candidates will be selected according to the local brightness, then their centers are localized with sub-pixel precision.
4. Show localization histogram (radius of gyration, intenisty) to filter bad localizations. **Important**: This filter makes sure that only individual beads are selected.

![](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/hist_popUp.png)

The identified and filtered localizations are displayed in the top right panel.

5. Repeat steps 2-4 until you see a satisfying selection of bead pairs
6. Calculate the local weighted mean (LWM) transformation between both channels.

![](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/transformation_finished.png)

The target registration error (TRE) will be calculated and shown as a result. Typically around 10 nm.

6. Save the transformation
