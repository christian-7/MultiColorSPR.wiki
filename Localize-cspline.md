We implemented a recently developed cspline-based localization routine into SPARTAN. Through GPU processing, the code allows fast and precise sub-pixel single molecule localization using experimental point spread functions. 

The cspline fitter was developed by the [Ries lab](https://www.embl.de/research/units/cbb/ries/index.html) and is available on [GitHub](https://github.com/jries/fit3Dcspline). 
> Li, Yiming, et al. "Real-time 3D single-molecule localization using experimental point spread functions." _Nature Methods_ 15.5 (2018): 367.

Select `Localize/Register > Localize cspline` from the SPARTAN menu.

![Spline Fitter](https://github.com/christian-7/MultiColorSPR/blob/splineFitter/documentation/splineFitter.png)

### Before you start: 

If you want to use an experimental point spread model, please use the calibration tool provided together with the spline fitter [code](https://github.com/jries/fit3Dcspline). Likewise, in order to test the fitter in general, the authors provide an easy to use application to do so. The documentation can be viewed [here](https://github.com/jries/fit3Dcspline/blob/master/User_guide_Ries.pdf).

The module `Localize cspline` in SPARTAN provides a convenient batch processing tool to run the calibrated fitter over multiple tiff stacks while automatically using sCMOS variance maps and the respective ROI coordinates (Input folder structure as typically generated during image acquisition with MicroManager). 

### Procedure:
 
1. Define input and output paths. The input path is the MicroManager save folder containing the tiff stacks as well as the metadata file.
2. Select the PSF calibration file and the sCMOS variance map (as .mat file). Both need to be generated before.
3. Define acquisition and localization parameters.
4. Initialize the fitter. During this step the input folder is indexed, the ROI is extracted from the metadata file and a ROI-specific variance map is generated. 
5. Localize. After finishing, a single localization file will be created and saved in the output folder.

