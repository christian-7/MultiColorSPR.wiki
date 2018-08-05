We implemented a recently developed cspline-based localization routine into SPARTAN. Through GPU processing, the code allows fast and precise sub-pixel single molecule localization using experimental point spread functions. 

The RCC dridt correction was developed by the [Huang lab](http://huanglab.ucsf.edu/) and is available via theit lab [website](http://huanglab.ucsf.edu/Resources.html). 
> Wang, Yina, et al. "Localization events-based sample drift correction for localization microscopy with redundant cross-correlation algorithm." _Optics express_ 22.13 (2014): 15982-15991.

Select `Localize/Register > Viewer / RCC` from the SPARTAN menu.

![Locs_Viewer](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/locs_viewer.png)

![Drift Trajectory](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/drift_traj.png)

![Before](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/rendered_before.png)
![After](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/rendered_after.png)