# Introduction to DIPY

DIPY is a free and open-source software library for the analysis of 3D/4D+ imaging in Python. It contains generic methods for spatial normalization, signal processing, machine learning, statistical analysis, and visualization of medical images. Additionally, it contains specialized methods for computational anatomy including diffusion, perfusion, and structural imaging. DIPY has many users from computational neuroanatomy and the medical data science field. DIPY is an international project which brings together scientists across labs and countries to share their state-of-the-art code and expertise in the same codebase, accelerating scientific research in medical imaging. DIPY is participating in GSoC this year for the 9th time.

# How to become a part of DIPY's Google Summer of Code 2026

GSoC is a program that allows students to learn by contributing to an open-source project while receiving a fellowship from Google, and mentorship from open-source software developers. For details about this year's GSoC, please refer to [this page](https://summerofcode.withgoogle.com/). 

Before considering becoming part of the DIPY GSoC, please read about our expectations.

All participants should have basic knowledge of scientific computing and development in Python. For a comprehensive introduction to these topics, please refer to the book [Effective Computation in Physics](http://shop.oreilly.com/product/0636920033424.do) by Katy Huff and Anthony Scopatz. However, you should be already familiar with data analysis using Python and Numpy before applying.

Be happy to ask questions directly in our forum https://github.com/dipy/dipy/discussions

# Advice

Potential candidates should take a look at the guidelines on how to [contribute to DIPY](https://github.com/dipy/dipy/blob/aaecdba94a98d0f2ad329932e7c24d31f646f0fd/.github/CONTRIBUTING.md). Making a small enhancement/bugfix/documentation fix/etc to DIPY already before applying for the GSoC can help you get some idea how things would work during the GSoC. The fix does not need to be related to your proposal. We have and will continue adding some beginner-friendly issues in Github. You can see some of them [here](https://github.com/dipy/dipy/issues?q=is%3Aissue+is%3Aopen+label%3ABeginner-friendly)  or all the issues [here](https://github.com/dipy/dipy/issues).

<h1 align="center"><u>Project Ideas</u></h1> 

**Notice 1:** More project ideas might appears **Stay tuned and check regularly this page!**

**Notice 2:** We want to provide the best mentoring to our students, **only 1 or 2 of these projects will be selected.** Not more! 

If you have any questions or if you want to contact a mentor:

- [open a new discussion](https://github.com/dipy/dipy/discussions/new) with GSOC as a category.

## Project 1. TDB

**_Difficulty:_** Beginner

**_Mentors:_** 

**_Description:_**

**_Time:_** 

**_Skills required:_** 


## Project 2. TBD

**_Difficulty:_** Intermediate

**_Mentors:_** 

**_Description:_**

**_Time:_** 
**_Skills required:_** 


## Project 3. DIPY algorithms Parallelization using GPU

**_Difficulty:_** Intermediate

**_Mentors:_** Serge Koudoro (contact via github discussion)

**_Description:_**

Many of our algorithms are compute bound so performance can be easily be improved via GPU. To realize this, the candidate will study some of the current algorithms, and start to implement a wgpu version. Despite lower performance than CUDA, WGPU is preferred due to its ability to be multiplatform and easy to install on any hardware.

**_Project Steps_**:

 - Step 1: Look at algorithms that are compute-bouds and Select the one with the highest performance rewards.
 - Step 2: Start WGPU-PY implementation.
 - Step 3: Benchmark performance improvement.
 - Step 4: Integrate and deploy performance improvement via ASV.
 - Step 5 (optional): Implement a second algorithms

**_Time:_** Full-time (350 hours) or Part-time (175 hours)

**_Skills Required:_** Python, cython, math, algorithms, optimization, WGPU


## Project 4. **Modernize DIPY Documentation**

**_Difficulty_**: Beginner

**_Mentors_**: Serge Koudoro, Maharshi Gor, Jong Sung Park

**_Description_**:


**_Time_**: Part-time (175 hours) or full-time (350 hours) project

**_Skills Required_**: Python, Sphinx.


