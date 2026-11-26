Step two: denoising (define, explore, and remove possible confounds)
================================================================

Click on the DENOISING tab. This step applies linear regression and band-pass filtering in order to remove unwanted motion, physiological, and other 
artifactual effects from the BOLD signal before computing connectivity measures. By default the system will start with three different sources of 
possible confounders: 1) BOLD signal from the white matter and CSF masks (5 dimensions each); 2) any previously-defined withinsubject covariate 
(realignment and scrubbing parameters); and 3) the main condition effects (condition blocks convolved with hrf). For each of the selected possible 
confounds you may change the number of dimensions (specifying how many temporal components are being used), the derivatives order (specifying how many 
successive orders of temporal derivatives are included in the model), and the order of polynomial expansion (specifying how many powers of each temporal 
component are to be used). For example, the realignment confound (derived from the estimated subject motion parameters) is defined by default by 6 
dimensions, and the derivative order is set to 1 indicating that in addition the first-order temporal derivative of the motion parameters should also be 
used as covariates. Similarly, the White Matter confound is defined by default by 5 dimensions and 0 derivative order (indicating that 5 PCA temporal 
components are being used, with not additional temporal derivative terms).

By default and unless specified otherwise all new projects that use the default CONN preprocessing steps will be automatically set up to use a 
combination of aCompCor (White and CSF ROIs, 5 components each), scrubbing (as many regressors as identified invalid scans), motion regression (12 
regressors: 6 motion parameters + 6 first-order temporal derivatives), and filtering in the Denoising step. In addition for task designs the main effect 
of task (direct BOLD signal changes associated with the presence/absence of a task) are also regressed out during this step unless specified otherwise. 
Additional/alternative denoising steps can be specified by adding/substituting effects listed in the ‘confounds’ list. For example GSR is performed when 
introducing the GrayMatter ROI as an additional regressor; ICA denoising is performed when entering in the confounds list the ROIs associated with all 
noise components identified during ICA (see ICA analyses below, method (3) of ROI definition).

The “Preview results” window in the right panel shows the total variance explained (r-square) by each of the possible confounding sources (for the 
selected subject/session data). The histogram plot at the center displays the voxel-to-voxel connectivity (r values) before, and after confound removal. 
Typically confounds introduce a positive bias in connectivity measures so the histogram of original connectivity values can appear “shifted” to the 
right. After confound removal the distribution of connectivity values appears approximately centered. Clicking on the “Quality Control” button allows 
the creation of a number of quality control plots to evaluate the quality of the denoising procedure and easily identify potential outlier subjects. All 
of the settings in the Denoising tab can be modified and the associates changes in the observed histograms and spatial maps are estimated and displayed 
in real time. Images are displayed in neurological format, hovering over the image will display voxel locations and reference areas3 .

Enter the band-pass filter information in the bottom-left box (two numbers, in Hz, defining the band-pass frequency window of interest), as well as any 
additional desired denoising options (detrending removes linear/quadratic/cubic trends within each functional session, and despiking applies a squashing 
function to reduce the influence of potential outlier scans).

By default CONN uses a regBP procedure for denoising (regression followed by band-pass filtering). Choose simultaneous if you prefer to use a simult 
procedure (simultaneous regression and band-pass filtering), or select individual elements in the ‘confounds’ list and mark the Filtered checkbox to 
select only a subset of regressors that should be regressed only within the frequency band of interest (using regBP and setting all regressors to 
filtered is exactly equivalent to using simult)

When finished, press the Done button. This will filter the functional data and remove the effect of the defined confounds on all brain voxels and 
regions of interest, and create condition-specific timeseries (voxel- and ROI- level) by concatenating the samples/scans for each condition across all 
sessions.

As with other steps, if, at some later point after having already run this Denoising step, you need to go back and modify any of the information in the 
Setup or Denoising tabs (e.g. adding more subjects, or modifying the denoising settings), remember to click Done again in this tab in order to propagate 
those changes from the Denoising to the First-level analyses tab again (you may select the option ‘do not overwrite (skip already processed 
subjects/ROIs)’ if the modifications in the Setup tab consisted simply in adding new subjects and/or defining new ROIs, since in those cases there is no 
need to repeat this step for the already processed subjects/ROIs).

**Methods used when denoising functional data**

After denoising your Functional data click on the ‘Methods’ button to have CONN generate an automated description of the specific procedures and methods 
used during denoising. This description is distributed under a public domain dedication license and it can be copied/pasted verbatim to your manuscript 
Methods section (or modified and/or used in any other way) without requiring any permission from us.

In the Methods GUI select the ‘describe Denoising (1st -level) steps” option (and, optionally, any additional CONN steps that you would like to include 
in the description). Select ‘export to html’ or ‘export to Word’ to export these descriptions directly to a .html or .docx file. An example of such 
description would be the following (the specific details will vary depending on your choice of denoising procedures):

Copy and paste the section below to your manuscript Methods section. This text is distributed under a Public Domain Dedication license (CC0 1.0) and it 
can be used, copied, modified, and distributed freely.

Methods

Results included in this manuscript come from analyses performed using CONN [1] (RRID:SCR_009550) release 19.a[2]  and SPM [3] (RRID:SCR_007037) release 
12.7771.

Denoising: In addition, functional data were denoised using a standard denoising pipeline [4] including the regression of potential confounding effects 
characterized by white matter timeseries (5 CompCor noise components), CSF timeseries (5 CompCor noise components), motion parameters and their first 
order derivatives (12 factors)[5] , outlier scans (below 30 factors)[6] , session effects and their first order derivatives (2 factors), and linear 
trends (2 factors) within each functional run, followed by bandpass frequency filtering of the BOLD timeseries [7] between 0.008 Hz and 0.09 Hz. CompCor 
[8,9] noise components within white matter and CSF were estimated by computing the average BOLD signal as well as the largest principal components 
orthogonal to the BOLD average, motion parameters, and outlier scans within each subject's eroded segmentation masks. From the number of noise terms 
included in this denoising strategy, the effective degrees of freedom of the BOLD signal after denoising were estimated to range from 31 to 45.8 
(average 43.6) across all subjects[10] .

References

Whitfield-Gabrieli, S., & Nieto-Castanon, A. (2012). Conn: a functional connectivity toolbox for correlated and anticorrelated brain networks. Brain 
connectivity, 2(3), 125-141.

[1]

[2] Nieto-Castanon, A. & Whitfield-Gabrieli, S. (2019). CONN functional connectivity toolbox: RRID SCR_009550, release

19. doi:10.56441/hilbertpress.1927.9364.

[3] Penny, W. D., Friston, K. J., Ashburner, J. T., Kiebel, S. J., & Nichols, T. E. (Eds.). (2011). Statistical parametric mapping: the analysis of 
functional brain images. Elsevier.

[4] Nieto-Castanon, A. (2020). FMRI denoising pipeline. In Handbook of functional connectivity Magnetic Resonance Imaging methods in CONN (pp. 17–25). 
Hilbert Press.

[5] Friston, K. J., Williams, S., Howard, R., Frackowiak, R. S., & Turner, R. (1996). Movement-related effects in fMRI time-series. Magnetic resonance 
in medicine, 35(3), 346-355.

[6] Power, J. D., Mitra, A., Laumann, T. O., Snyder, A. Z., Schlaggar, B. L., & Petersen, S. E. (2014). Methods to detect, characterize, and remove 
motion artifact in resting state fMRI. Neuroimage, 84, 320-341.

[7] Hallquist, M. N., Hwang, K., & Luna, B. (2013). The nuisance of nuisance regression: spectral misspecification in a common approach to resting-state 
fMRI preprocessing reintroduces noise and obscures functional connectivity. Neuroimage, 82, 208-225.

[8] Behzadi, Y., Restom, K., Liau, J., & Liu, T. T. (2007). A component based noise correction method (CompCor) for BOLD and perfusion based fMRI. 
Neuroimage, 37(1), 90-101.

[9] Chai, X. J., Nieto-Castanon, A., Ongur, D., & Whitfield-Gabrieli, S. (2012). Anticorrelations in resting state networks without global signal 
regression. Neuroimage, 59(2), 1420-1428.

[10] Nieto-Castanon, A. (2022). Preparing fMRI Data for Statistical Analysis. In M. Filippi (Ed.). fMRI techniques and protocols. Springer. 
doi:10.48550/arXiv.2210.13564


