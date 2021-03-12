The STORM simulator can be accessed through the SPARTAN software in the [MultiColorSPR](https://github.com/christian-7/MultiColorSPR) repository. A simplified version is provided with the script `simulate_particles_fromGT_1C.mat`. The description below can also be found in the SPARTAN wiki. 

***


We provide a simple SMLM particle simulator that generates localization maps from ground truth models. The folder [SMLM simulator](https://github.com/christian-7/MultiColorSPR/tree/master/smlm_simulator) contains all required files as well as a ground truth example. The simulator populates each simulated label with localizations according to measured distributions for photon count, localization precision, as well as on- and off-time 

Select `STORM Simulator` from the SPARTAN menu.

![](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/simulator.png)

1. Load the ground truth. X,Y,Z coordinates (nm) in CSV format. 
2. Select the labelling efficiency, the number of noise molecules and press `Initialize`.
3. `Preview` will show a randomly selected particle according from the initialized particle library.

![](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/sim_preview.png)

4. Select the number of particles to be simulated as well as the number of frames. 
5. `Start Simulation` will start the simulator. Depending on the size of the structures (i.e. the number of simulated molecules) this step will take some time. The progress is displayed as a progress bar.
6. Once the simulation finishes, you can look at the result by pushing `View Result`. 
7. If the results are satisfying, save the particles. 

![](https://github.com/christian-7/MultiColorSPR/blob/master/documentation/view_result.png)
  

