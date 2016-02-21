Here is what we did to release 0.11.0:

1. Added a couple of lines in the Changelog saying:

* 0.11.0 (Friday, 21 February 2016)

Updated release0.11.rst in the docs with the change log using tools/github_stats.py

Changes pushed to nipy/dipy master

2. Checked out a new branch, maint/0.11.x branch and:

rebased it on top of nipy-dipy/master
pushed it to to nipy/dipy

3. Change dipy/info.py to set version to 0.11.0 and committed that

4. make distclean
    git clean -fxd
    make source-release

5.  Register and upload to pypi:

     python setup.py register
     python setup.py sdist --formats=gztar,zip upload

6. git tag -am “Release 0.11" 0.11.0
    git push upstream 0.11.0

Wheels can be uploaded after the branch and tag are pushed (but only then!) https://github.com/MacPython/dipy-wheels

This is done by pushing an empty commit to that repo (see docs there for details). Once that’s done, manually download the
wheels and upload them to pypi.

7. For neurodebian we need also to put the examples in a tar.gz file (from dipy/doc/examples_built)
     dipy-0.11/doc/examples_built/

And provide that to yarik/michael

Long releasing (full description)

http://nipy.org/dipy/devel/make_release.html

Promotion

1. Mail the lists
2. Create FB page
3. Update G+ page
4. Tell friends
5. Tell in Neurostars

Todo
1. Add citation in website
2. Create gif