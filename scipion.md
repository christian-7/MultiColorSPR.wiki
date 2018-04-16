# Setup and install Scipion

This package provides a small MATLAB interface to reconstruction routines provided by Scipion. The purpose of this interface is to conveniently setup and run single and multiparticle reconstruction workflows that are known to work for super-resolution microscopy. There are two options available in this interface. One uses an installation of Scipion that you have already installed yourself; the second uses [Docker](https://www.docker.com/) to download and launch a prebuilt version from DockerHub. If you already have Docker installed, then this will likely be the easiest approach.

## Option 1: Native Scipion installation

1. You will need to follow the instructions to download and install Scipion 1.2 as detailed at https://github.com/I2PC/scipion/wiki/How-to-Install. Note that, at the time of this writing in April, 2018, Windows was not a supported operating system for Scipion.

2. Navigate to the root Scipion folder and install the necessary EM packages using this command:

```
./scipion install \
    chimera \
    ctffind \
    ctffind4 \
    eman \
    frealign \
    relion \
    spider
```

3. Once installed, add the following code to either an existing startup.m file or create a new one:

```
%% User configuration
%
spartanPath = fullfile('/', 'path', 'to', 'spartan', 'source');
srcPath = fullfile(spartanPath, 'functions');
scipionPath = fullfile('/', 'path', 'to', 'scipion', 'source');

addpath(spartanPath);
addpath(srcPath);

%% Initialize the environment
% 
env = utils.SpartanEnv.getEnvironment();

env.spartanPath = spartanPath;
env.scipionPath = scipionPath;
env.scipionPairedTemplate = fullfile(srcPath, '+em', ...
                                     'scipion_paired_workflow.json');

clear
```

4. Edit the lines defining the `spartanPath` and `scipionPath` variables to point to the root directory for this software project and Scipion, respectively.

5. Save the file. On Linux, startup.m files are often placed in /home/USER/Documents/MATLAB, but you may need to verify this for your own particular machine. (See https://ch.mathworks.com/help/matlab/matlab_env/add-folders-to-matlab-search-path-at-startup.html#btpajlr for more information.)

6. Restart MATLAB for the changes to take effect.

7. In the command window, type `env = utils.SpartanEnv.getEnvironment();`. This returns a structure containing the information you just specified and assigns it to `env`. You can display this information by typing `env` in the command window to print the data to the screen. Importantly, the data stored inside this environment variable should persist, even if `env` is deleted. If you change the values of the structure's fields, the changes will remain until MATLAB is closed and restarted.

## Option 2: Docker image

1. Install Docker for your system by following the instructions [here](https://docs.docker.com/install/). On Linux, ensure that your user account has access to the Docker daemon by adding it to the docker group as described [here](https://docs.docker.com/install/linux/linux-postinstall/).

2.  

# What is Scipion?

According to the [Scipion website](http://scipion.i2pc.es/):

> Scipion is an image processing framework to obtain 3D models of macromolecular complexes using Electron Microscopy.