The following are ideas for projects that could be undertaken as part of the Google Summer of Code 2015: 

- Efficient model fitting for microstructure modelling: Implement Fast nonlinear least-squares and convex optimizers to fit models of microstructure with many parameters e.g. ActiveAx, CHARMED etc.

- Nipype integration: improve the integration of dipy with nipype. 

- Improve the dipy.viz.fvtk module: create a more generic API that allows visualization of peaks, ODFs volumes and streamlines in the correct space. Also implement VTK's network visualization in fvtk. Many other things can be added here for example enabling recording of 3D animations of the brain, create glass effects etc.

- Creating user interfaces: create easier-to-grok user interfaces to common tasks: reconstruction, tracking, and visualization, including a set of command-line tools to complement the existing API. 

- Diffusion Kurtosis Imaging: complete the work on the DKI reconstruction method (see: https://github.com/nipy/dipy/pull/233). (Eleftherios: There are already 3 people working on this let me ask them first.)

- Visualizations in the Jupyter notebook. Use xtk, vispy, or other things to make it possible to create interactive visualizations in the notebook. (Eleftherios: what is a Jupyter notebook?)

- Tractometry: extracting properties of the ROI defined by streamlines and bundles.(Eleftherios: too easy I already have most of this done.)

- Local PCA denoising: implement LPCA or other advanced denoising techniques

- Dipy website: increase responsiveness and look-and-feel of the dipy website and add galleries etc. Maybe integrate also WebGL and IPython interactivity in the website.

- EPI and other types of correction and preprocessing. 

- Offline quality assurance (QA) using a publicly available dataset: For example using the Human Connectome dataset create tools for testing the quality of tracking with real data.

- Add multithreading (OpenMP) capabilities to SyN: look at SLR for inspiration.

- Create accurate tissue classifiers to guide tracking: those can be using T1 or DWI data. If with
DWI is even more accurate than T1 it's a bonus ;)

- Optimal BET: brain extraction both for T1 and B0 images which works for severely deformed brains (e.g. from accidents) using a template and SyN.