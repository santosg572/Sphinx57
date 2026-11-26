Options Setup
=============

Click on the Options button for additional analysis options. Select the type of analyses that you wish to perform (ROI-to-ROI, seed-to-voxel, and 
voxel-to-voxel). For voxel-based analyses define the desired analysis space (by default volume-based analyses using isotropic 2mm voxels; you may 
indicate surfacebased analyses only if you have selected Freesurfer generated structural volumes for all of your subjects) as well as the type of 
analysis mask to be used (by default a gray matter template mask).

Last select if you wish optional/additional output files to be created by the toolbox during the Setup and Denoising steps (these are files that are not 
necessary for any of the CONN-based analyses, but could be useful for example if you plan to export some of the toolbox intermediate results to other 
packages; e.g. confound-corrected BOLD timeseries, first-level seed-to-voxel r- or p-maps, etc.).

When finished defining the experiment data in the Setup tab press Done in order to run the Setup processing pipeline.

This will import the functional data for each session. If the gray/white/CSF ROIs have not been defined before, this step will perform segmentation of 
the structural data in order to define these masks (in this case, after this process is finished come back to Setup to inspect the resulting ROIs for 
possible inconsistencies). Last, this step will also extract the voxel-level and ROI-level time-series for each session (performing PCA on the 
within-ROI activations when appropriate). All of this information will be then propagated to the Denoising tab (see below) which will become 
active/available allowing you to proceed with the next step in your processing/analysis pipeline (denoising your data).

If, at some later point after having already run this Setup step, you need to go back and modify any of the information in the Setup tab (with the 
exception of Setup.Covariates 2nd -level), after making those changes in the Setup tab remember to click on Done again in order to propagate those 
changes to the Denoising tab again (you may select the option ‘do not overwrite (skip already processed subjects/ROIs)’ if the modifications in the 
Setup tab consisted simply in adding new subjects and/or defining new ROIs, since in those cases there is no need to repeat this step for the already 
processed subjects/ROIs). Note that the same will need to be done in the Denoising tab in order to propagate those changes to the first-level analysis 
tab, etc.

The Save / Save as button will save the CONN project setup configurations in a .mat file, which can be loaded later (Load button). Note that in addition 
to your manually saving your project, this .mat file will also be automatically saved each time the Done button is pressed on any of the Setup, 
Denoising, First-level analyses, or Second-level results tabs.


