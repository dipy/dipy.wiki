We are happy to announce our application for the Google Summer of Code 2015. 

If you are interested in participating as a student, please read [this](https://wiki.python.org/moin/SummerOfCode/Expectations) first.

GSoC is a project the enables students to learn by contributing to an open-source project, while receiving a stipend from Google, and mentorship from open-source software developers. For details about this year's GSoC, please refer to [this page](http://www.google-melange.com/gsoc/homepage/google/gsoc2015).

All participants should have a basic knowledge of scientific programming in Python.
Recommended book [Python for Data Analysis by Wes McKinney](http://shop.oreilly.com/product/0636920023784.do). 


Here are the projects we offer to mentor this summer:

1. **User scripting APIs and Nipype integration** 
 
    Description: Dipy implements a virtually unprecedented combination of analysis techniques for diffusion MRI. 
    But using dipy currently requires advanced scripting skills. To make dipy useful for more researchers, we are    
    aiming to make some of the functionality available through easier-to-grok user interfaces to common tasks:  
    reconstruction, tracking, and visualization, as well as statistical analysis. In addition, this project will 
    aim to build a set of command-line tools to leverage these interfaces. 
    Finally, [Nipype](http://nipy.org/nipype/) provides a powerful framework for combining dipy within the context 
    of complete analysis pipelines, and combine dipy with other tools. This project will improve the integration 
    of dipy with nipype and add offline testing.

    Difficulty: intermediate. 

    Skills required: Acquaintance with nipype is helpful, but not necessary. 
    
    Mentors: [Eleftherios Garyfallidis, Matthew Brett, Chris Filo Gorgolewski] (mailto:garyfallidis@gmail.com). 

1. **3D visualizations**

    Description: The main tool for 3D visualization in dipy is the dipy.viz.fvtk module. 
    This creates [beautiful images](https://www.youtube.com/watch?v=kstL7KKqu94), but the functionality is 
    currently limited, and we would like to expand it. This project will create a more generic API that allows 
    visualization of peaks, ODFs, volumes and streamlines in the correct space. Also implement VTK's network 
    visualization in fvtk. Get creative! Many other things can be done here! For example enabling recording of 3D 
    animations of the brain, create glass effects etc. 

    Difficulty: high. 

    Skills required: acquaintance with VTK is helpful, but not necessary. 

    Mentor: [Eleftherios Garyfallidis](mailto:garyfallidis@gmail.com) 

1. **Efficient model fitting for microstructure modelling**. 

    Description: Models of the brain microstructure that take into account information from multiple tissue compartments (such as [ActiveAx](http://www.ncbi.nlm.nih.gov/pubmed/20580932) and [CHARMED](http://www.ncbi.nlm.nih.gov/pubmed/15979342)) estimate many parameters. As previously [demonstrated](http://www.ncbi.nlm.nih.gov/pubmed/25462697), one way to overcome this challenge is by posing this fitting problem as a convex optimization problem. The goal of this project will be to implement fast nonlinear least-squares and convex optimizers to fit this type of models.

    Difficulty: high. 

    Skills required: acquaintance with optimization; acquaintance with diffusion modeling. 

    Mentor: [Ariel Rokem](mailto:arokem@gmail.com).  

1. **Diffusion Kurtosis Imaging**

    Description: [Diffusion Kurtosis Imaging](http://www.ncbi.nlm.nih.gov/pubmed/20632416), or DKI, is a method 
    that estimates the parameters of higher-order statistics in DWI data with multiple b-value measurements (such 
    as measurements from the [Human Connectome Project](http://www.humanconnectome.org/). This allows us to make 
    inferences about properties of the tissue that are not readily available with other methods, such as DTI. We 
    have already [begun](https://github.com/nipy/dipy/pull/233) the work on an implementation of this algorithm, 
    but the work needs to be completed, and there is still much to do here.

    Difficulty: high. 
    
    Skills required: acquaintance with diffusion MRI. 
    Mentor: [Ariel Rokem](mailto:arokem@gmail.com)

1. **EPI and other types of motion correction and preprocessing**.

    Description: The first few steps in the analysis of DWI data are often crucial. Currently, we do not have  
    implementations of these steps (e.g. motion and eddy-current correction) and we rely on external tools. We 
    would like to change that! In this project, we will aim to create a full, and flexible, framework for 
    preprocessing of DWI data. 

    Difficulty: super high. 

    Skills required: acquaintance with MRI preprocessing methods. 

    Mentor: [Eleftherios Garyfallidis](garyfallidis@gmail.com)

1. **Offline quality assurance (QA) using a publicly available dataset**

    Description: The ultimate demonstration of a tool is in its use in realistic and important cases. The analysis 
    of high-quality publicly available data-sets 
    (e.g. from the [Human Connectome Project](http://www.humanconnectome.org/)) is one compelling case. The goal 
    of this project, is to create a pipeline for analysis of such a data-set, and to reproducibly execute this 
    analysis as a way to benchmark the tools available through dipy, and perform QA, to detect regressions in the 
    performance these tools. This will also be a public show-case of the project, as a way to interest new users. 

    Difficulty: intermediate. 

    Skills required: acquaintance with diffusion MRI, and with dipy. 

    Mentor: [Ariel Rokem](mailto:arokem@gmail.com) and [Eleftherios Garyfallidis](garyfallidis@gmail.com)

1. **Tissue classifiers for tracking**

    Description: Research in the last couple of years has shown that using a tissue classifier in tracking can be of great benefit for creating more accurate tracks, more efficiently. The goal of this project will be to create accurate tissue classifiers to guide tracking. To do that, we will assess classifiers using T1-weighted or DWI data. There will be a great benefit to discovering that we can do this more accurately with DWI than with T1-weighted images!

    Difficulty: high. 

    Skills required: acquaintance with diffusion MRI. 

    Mentor: [Eleftherios Garyfallidis](mailto:garyfallidis@gmail.com)



