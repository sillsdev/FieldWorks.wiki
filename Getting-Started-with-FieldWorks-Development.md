The FieldWorks project consists of several git repos. To make setup easier we created several scripts in the fwmeta.git repo.

# Requirements

# Getting the git repos

Start by cloning the fwmeta.git repo and running the initrepo script. On Windows, open Git Bash window. Then run the following commands. It is assumed that you install the FieldWorks source code in subdirectories of c:\fwrepo. If you want to put it somewhere else or if you're running Linux you have to adjust the commands accordingly:

    cd /c/
    git clone git://github.com/sillsdev/fwmeta.git fwrepo
    cd fwrepo
    fwmeta/initrepo

This will ask several questions and give the opportunity to specify the repos that you want to clone, as well as the branches you want to clone.

The following two repos are essential if you make any changes to the FW source code: `FieldWorks` and `FwSampleProjects`.

You need at least the branches `master` and `develop`.

