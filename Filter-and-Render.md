In order to  generate a particle library that can be used for 3D reconstruction, the segmented particles need to be filtered and then rendered into an image. The `Filter and Render` function will process the segmented particle dataset to 
1) remove unspecific labeling noise 
2) separate neighbouring particles 
3) calculate a number of shape and quality descriptors to allow further filtering and `orientational selection`.

Select `Particles > Filter and Render` from the SPARTAN menu.

![](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/particle_filter.png)

Load the segmented particle dataset and press `Filter Locs` to initiate the first particle filter. This will open a new window, where histograms of the main filtering parameters (_localizations per particle, photons, uncertainty_) are shown together. Select and save the filtering parameters.  

![](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/first_filter.png)

Next, the particles will be filtered using density-based clustering with DBSCAN. This filter will identify only the large and dense particles and thereby remove unspecific labelling noise typically occurring around the particles as well as separate neighbouring particles. DBSCAN has two input parameters, the number of neighbour localizations _k_ and the distance between them _eps_. These two parameters need to be set before to allow accurate clustering performance. Selecting `define DBSCAN` to open a new window, where _k_ and _eps_ can be varied and tested on a selected single particle from the dataset.

If the DBSCAN result is satisfying, click `Save Parameters` to save and return to the main GUI. 

![](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/define_DBSCAN.png)

Click `Run DBSCAN` to run DBSCAN clustering for the full particle dataset. 

Select `calculate shape descriptors` and then examine the result after clicking `Plot Summary`. 

Two new windows will open showing a histogram overview of the calculated shape descriptors that can then be used to define a third filter to select the desired particle population. For our data, we found that the number of localizations, the radius of gyration, the eccentricity as well as the FRC resolution are the best filtering parameters, but this can be modified according to the specific structure. 

Render and save the selected particle subset. 

 






