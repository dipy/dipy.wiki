# Proposal Title: Level up DIPY User Guide and CLI Guide

## About our Organization

DIPY is a free (BSD-3) and open-source software library that addresses a significant challenge in neuroscience and medical imaging by providing a comprehensive suite of tools for processing and analyzing diffusion MRI data. It contains generic methods for spatial normalization, signal processing, machine learning, statistical analysis, and visualization of medical images. Additionally, it contains specialized methods for computational anatomy including diffusion, perfusion, and structural imaging. DIPY has many users from the computational neuroanatomy and medical data science fields.

From the start, DIPY has been an international project which brings together scientists across labs and countries to share their state-of-the-art code and expertise in the same codebase, accelerating scientific research in medical imaging.

The project has a diverse user base that includes neuroscientists, medical researchers, clinicians, and imaging specialists who rely on diffusion MRI data for various applications, such as understanding brain connectivity, studying neurological disorders, and designing treatment plans.

Contributors to the DIPY project come from academia, research institutions, and the broader open-source community. They include developers, scientists, engineers, and enthusiasts who contribute code, documentation, and expertise to improve the library's functionality and usability.

The DIPY project has been in existence for several years, with its origins dating back to the early 2010s. Over the years, it has evolved into a mature and widely used tool in the field of medical imaging.

DIPY project was grateful to be part of the Google Season of Docs program in 2020, which introduced the CLI documentation for our non-developer user.


## The Problem

DIPY users come with different amounts of background knowledge to the project. Some are medical doctors, neuroscientist, etc. All this imply a different level coding . Understanding the core concepts is critical to your success as a user installing Flux.

Other users are past the hurdles of the initial setup, but are looking at ways to simplify operations or to further automate processes. The docs currently contain most of what users need, the information might be just a bit hard to find. Reflecting the different stages of preparation, knowledge and state of implementation clearly in the navigation and information architecture will be beneficial.

Solving the problem will help our users find their way around more easily, they will have a more seamless experience and feel more self-effective. For us as a community, it will likely result in having to respond to less support requests.

DIPY serves many kinds of users: students that have a first time contact with the neuroimaging field, educators, researchers, medical doctors, software developers. In summary, DIPY's 10 year documentation needs to be reshaped and improved. We want to provide ways to guide those users to the parts of the documentation most relevant to them. We would love to work with a technical writer that can help us address this challenge.

About our Documentation
-----------------------

|   | DIPY | FURY |
|---|------|------|
| Latest version  | https://dipy.org | https://fury.gl |
| tutorials | https://dipy.org/tutorials/ | http://fury.gl/latest/auto_tutorials/index.html |
| reference guide | https://dipy.org/documentation/latest/reference/ | http://fury.gl/latest/reference/index.html |
| developer docs | https://dipy.org/documentation/latest/devel/ | http://fury.gl/latest/symlink/contributing.html |
| GitHub repository | https://github.com/dipy/dipy | https://github.com/fury-gl/fury |

**The state of DIPY documentation**: We have complete reference documentation for most of the functions and classes exposed to users, although most of the functions are missing a usage example. Our User and Developer Guide needs to be updated and be made more consistent. Also, we need to create the documentation of our new CLI feature. Overall, offering a better experience will be valuable for our users!

**DIPY + FURY documentation generation**: All our documentation and websites are built with [Sphinx](http://www.sphinx-doc.org). Sphinx generates static websites (making them easy to deploy) and provides extensive functionality to
transform plain-text *reStructuredText* documents to HTML, as well as extract and cross-link documentation automatically from docstrings in Python source code.  Reference documentation follows the [NumPy docstring standard](https://numpydoc.readthedocs.io/en/latest/format.html). A detailed guide on how to document functions, classes, and other objects can be found [here](https://www.numpy.org/devdocs/docs/howto_document.html).

**DIPY + FURY approach to documentation work**: Documentation tasks and issues are maintained on our GitHub issue tracker for [DIPY](https://github.com/dipy/dipy/issues) and [FURY](https://github.com/fury-gl/fury/issues). Changes to the documentation are made via pull requests on GitHub, and reviewed with our standard review process which is the same for documentation and code (see [DIPY contributing guide](https://github.com/dipy/dipy/blob/master/CONTRIBUTING.md) or [FURY contributing guide](http://fury.gl/latest/symlink/contributing.html)). Any new feature should be documented and followed by a tutorial. There is no dedicated "documentation manager" so every developer can review, improve, or comment on the improvement.


## Project Scope

- Improving the structure and content of https://dipy.org/
- Reviewing and improving the structure of the documentation
- Producing a roadmap or list of work items for engaging the community in further documentation work 
- Rewriting the User and Developer Guides.
- Adding non-textual images (illustrations, animations, graphics) to enhance the textual explanations
- Improving consistency across the documentation.
- Create documentation for the new command-line interface.


## Measuring the Success


## Timeline

Medical Imaging can be intimidating with a lot of hard concept and technical word. The project will take approximately 6 months to complete and we assume that the tech writer will be in part time hours (10-15 hours/week) during this period. After the technical writer is hired, we'll begin with orientation and onboarding. Once the technical writer is ready, he/she can start to level up DIPY User Guide and the CLI Documentation.

Month | Action Items
-- | --
May | Technical writer orientation, software setup, onboarding, first task: blog posts migration.
June | Audit the most frequent questions on our forum / Chat / discord and start to improve the [Recipes Documentation Page](https://docs.dipy.org/stable/recipes) to answer them
July | Finalize the [Recipe Documentation Page](https://docs.dipy.org/stable/recipes). Reorganize and Make more user friendly the current [CLI documentation Page](https://docs.dipy.org/stable/interfaces/index.html)
August | Create/build all missing tutorials/documentation for the new DIPY CLI's
September | Interact with the community via DIPY online meeting to get the friction log and start User Guide reorganization/improvement 
October | Level up DIPY user guide documentation based on user feedback.
November | Project completion, case study, and evaluation



## Project Budget

Budget item | Amount | Running total | Notes/justifications
-- | -- | -- | --
Technical writer | $6240 | $6240 |
Volunteer stipends | $500 | $7740.00 | 3 volunteer stipends x 500 each
TOTAL |   | $7740 |

## Additional information





Contact
-------

As a community-driven project we try to have all conversations about DIPY and FURY in public:
- All discussions related to the *development* of DIPY (which includes GSoD) can occur on the [DIPY mailing list](https://mail.python.org/mailman3/lists/dipy.python.org/). Please register and post to that list for discussing a GSoD proposal or idea. Also, you can use [our chat on gitter](https://gitter.im/nipy/dipy). 
- All discussions related to the *development* of FURY (which includes GSoD) can occur on the [FURY mailing list](https://mail.python.org/mailman3/lists/fury.python.org/). Please register and post to that list for discussing a GSoD proposal or idea. Also, you can use [our chat on Discord](https://discord.gg/6btFPPj).




