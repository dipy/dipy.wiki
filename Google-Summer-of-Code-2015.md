We are happy to announce our application for the Google Summer of Code 2015. 

If you are interested in participating as a student, please read [this](https://wiki.python.org/moin/SummerOfCode/Expectations) first.

GSoC is a project the enables students to learn by contributing to an open-source project, while receiving a stipend from Google, and mentorship from open-source software developers. For details about this year's GSoC, please refer to [this page](http://www.google-melange.com/gsoc/homepage/google/gsoc2015).

All participants should have a basic knowledge of scientific programming in Python.
Recommended book [Python for Data Analysis by Wes McKinney](http://shop.oreilly.com/product/0636920023784.do). 

Here are the projects we offer to mentor this summer:

1. **3D visualizations**

    Description: The main tool for 3D visualization in dipy is the dipy.viz.fvtk module. 
    This creates [beautiful images](https://www.youtube.com/watch?v=kstL7KKqu94), but the functionality is currently limited, and we would like to expand it. This project will create a more generic API that allows visualization of peaks, ODFs, volumes and streamlines in the correct space. Also implement VTK's network visualization in fvtk. Get creative! Many other things can be done here! For example enabling recording of 3D animations of the brain, create glass effects etc. 

    Difficulty: high. 

    Skills required: acquaintance with VTK is an advantage, knowledge of 3D graphics is required. 

    Mentors: [Eleftherios Garyfallidis](mailto:garyfallidis@gmail.com) and [Ariel Rokem](mailto:arokem@gmail.com).

1. **Efficient model fitting for microstructure modelling**. 

    Description: Models of the brain microstructure that take into account information from multiple tissue compartments (such as [ActiveAx](http://www.ncbi.nlm.nih.gov/pubmed/20580932) and [CHARMED](http://www.ncbi.nlm.nih.gov/pubmed/15979342)) estimate many parameters. As previously [demonstrated](http://www.ncbi.nlm.nih.gov/pubmed/25462697), one way to overcome this challenge is by posing this fitting problem as a convex optimization problem. The goal of this project will be to implement fast nonlinear least-squares and convex optimizers to fit this type of models.

    Difficulty: high. 

    Skills required: acquaintance with optimization; acquaintance with diffusion modeling. 

    Mentors: [Ariel Rokem](mailto:arokem@gmail.com) and [Eleftherios Garyfallidis](mailto:garyfallidis@gmail.com).  

1. **Diffusion Kurtosis Imaging**

    Description: [Diffusion Kurtosis Imaging](http://www.ncbi.nlm.nih.gov/pubmed/20632416), or DKI, is a method that estimates the parameters of higher-order statistics in DWI data with multiple b-value measurements (such as measurements from the [Human Connectome Project](http://www.humanconnectome.org/). This allows us to make inferences about properties of the tissue that are not readily available with other methods, such as DTI. We have already [begun](https://github.com/nipy/dipy/pull/233) the work on an implementation of this algorithm, but the work needs to be completed, and there is still much to do here.

    Difficulty: high. 
    
    Skills required: acquaintance with diffusion MRI. 
    Mentors: [Ariel Rokem](mailto:arokem@gmail.com) and [Eleftherios Garyfallidis](mailto:garyfallidis@gmail.com)

1. **Offline quality assurance (QA) using a publicly available dataset**

    Description: The ultimate demonstration of a tool is in its use in realistic and important cases. The analysis of high-quality publicly available data-sets (e.g. from the [Human Connectome Project](http://www.humanconnectome.org/)) is one compelling case. The goal of this project, is to create a pipeline for analysis of such a data-set, and to reproducibly execute this analysis as a way to benchmark the tools available through dipy, and perform QA, to detect regressions in the performance of these tools. This will also be a public show-case of the project, as a way to interest new users. 

    Difficulty: intermediate. 

    Skills required: acquaintance with diffusion MRI, and with dipy. 

    Mentors: [Ariel Rokem](mailto:arokem@gmail.com) and [Eleftherios Garyfallidis](garyfallidis@gmail.com)

1. **Tissue classifiers for tracking**

    Description: Research in the last couple of years has shown that using a tissue classifier in tracking can be of great benefit for creating more accurate representations of the underlying white matter anatomy. The goal of this project will be to create accurate tissue classifiers to guide tracking. So this is basically an image segmentation task. To do that, we will have to implement a couple of popular algorithms using T1-weighted and/or invent a new one using DWI data. Sounds fun?

    Difficulty: intermediate. 

    Skills required: acquaintance with diffusion MRI and image segmentation. 

    Mentors: [Eleftherios Garyfallidis](mailto:garyfallidis@gmail.com) and [Ariel Rokem](mailto:arokem@gmail.com)


