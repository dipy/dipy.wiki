# Introduction to DIPY

DIPY is a free and open source software library for computational neuroanatomy and medical data science. DIPY contains algorithms for diffusion magnetic resonance imaging (dMRI) analysis and tractography but also contains implementations of other computational imaging methods such as denoising and registration that are applicable to the greater medical imaging and image processing communities. Additionally, DIPY is an international project which brings together scientists across labs and countries to share their state-of-the-art code and expertise in the same codebase, accelerating scientific research in medical imaging. DIPY is participating in GSoC this year for the 4th time.

# How to become a part of DIPY's Google Summer of Code 2020

GSoC is a program that allows students to learn by contributing to an open-source project while receiving a fellowship from Google, and mentorship from open-source software developers. For details about this year's GSoC, please refer to [this page](https://summerofcode.withgoogle.com/).

Before considering becoming part of the DIPY GSoC, please read about our expectations.

All participants should have basic knowledge of scientific computing and development in Python. For a comprehensive introduction to these topics, please refer to the book [Effective Computation in Physics](http://shop.oreilly.com/product/0636920033424.do) by Katy Huff and Anthony Scopatz. However, you should be already familiar with data analysis using Python and Numpy before applying.

Be happy to ask questions directly in our Gitter channel https://gitter.im/nipy/dipy

# Advice

Potential candidates should take a look at the guidelines on how to [contribute to DIPY](https://github.com/dipy/dipy/blob/master/CONTRIBUTING.md). Making a small enhancement/bugfix/documentation fix/etc to DIPY already before applying for the GSoC is a requirement from the PSF; it can help you get some idea how things would work during the GSoC. The fix does not need to be related to your proposal. We have and will continue adding some beginner friendly issues in github. You can see some of them [here](https://github.com/dipy/dipy/issues).

# Projects

## DIPY support for DICOM files

Description: Magnetic resonance imaging (MRI) is often stored in Digital Imaging and Communications in Medicine (DICOM) format. We want to provide DIPY users support for reading and writing to DICOM files. And also have an additional option to convert from DICOM to NIFTI file format. 

Difficulty: Intermediate

Skills required: Python/Cython, medical imaging. 

Mentors: [Bramsh Chandio](bqchandi@iu.edu) and [Eleftherios Garyfallidis](elef@indiana.edu )

## DIPY support for MRI templates

Description: Write fetchers for hosting and fetching the data for several publicly available MRI templates. Which will can be used for registration of MRI data. Additionally, provide support for those templates as option in the DIPY workflows for registration. 

Difficulty: Intermediate

Skills required: Python. 

Mentors: [Bramsh Chandio](bqchandi@iu.edu) and [Javier Guaje Guerra](jrguajeg@iu.edu )

## Deep learning based MRI registration

Description: Implement a deep learning method for MRI registration and add trained model in DIPY for users.

Difficulty: High

Skills required: Python, Deep Learning. 

Mentors: [Shreyas Fadnavis](shreyasfadnavis@gmail.com ) and [Serge Koudoro](skab12@gmail.com )

## Extend Dipy_horizon workflow

Description: Extend dipy_horizon workflow by adding more options for the visualization of the diffusion data. Add support for visualization of odfs generated from diffusion data. Create an option in the horizon workflow to project anatomical measures such as functional anisotropy (FA), mean diffusitivity (md), etc on the white matter tracts and visualize them. 

Difficulty: Intermediate

Skills required: Python, Deep Learning. 

Mentors: [[Bramsh Chandio](bqchandi@iu.edu) and [Javier Guaje Guerra](jrguajeg@iu.edu )
