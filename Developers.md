The developer version integrates tracing contours in PyReconstruct with ongoing machine-guided segmentation efforts in our lab. This version allows you to export images and contours via the command line as labeled zarrs that can be viewed in Neuroglancer, which is included.

Currently, the developer version is available in Linux/macOS, but can be run through WSL (Windows Subsystem for Linux) in Windows 11.


# Table of Contents

1.  [Set up / install](#org90ce12d)
2.  [Launch PyReconstruct](#org5e25656)
3.  [Make zarrs from contours](#orgcdcd685)
4.  [Use TOML for config](#orge844d0d)
5.  [View zarrs in Neuroglancer](#orgaea3414)


<a id="org90ce12d"></a>

# Set up / install

Before setting up the developer version of PyReconstruct, make sure you have `git`, `make`, and `conda`.

Clone the repo and change your working directory:

    git clone https://github.com/synapseweb/PyReconstruct
    cd PyReconstruct/dev

Take a look at the Makefile options:

    make

Create the environment (the following creates a Conda virtual environment named `pyrecon_dev`, links shell scripts, creates aliases, and adds the repo to the environment's `sys.path)`:

    make env

(You can change the default name of the virtual environment by changing `ENV_DIR` in the `Makefile` before running `make env`.)

`link_shell.sh`, which is executed with the above command, adds commands into your virtual environment, modifies pre- and post-environement activation hooks, and amends `sys.path` to include the repo root. To check that these scripts were linked properly, we have included a simple test command, which should produce output to the terminal. Test it by running the following:

    conda activate pyrecon_dev
    yas-queens

Should the above fail on your machine (likely due to an issue with environment variable inheritance), make sure the virtual environment is activated and source the script manually:

    conda activate pyrecon_dev
    ENV_DIR=$CONDA_PREFIX source link_shell.sh

Finally, re-run the test command above and make sure you get output.


<a id="org5e25656"></a>

# Launch PyReconstruct

Make sure the virtual environment is activated and run PyReconstruct:

    conda activate pyrecon_dev
    PyReconstruct

`PyReconstruct` is also aliased to `pyrecon` and `pr`. (Note: `make env` will not overwrite aliases already present in your terminal.)


<a id="orgcdcd685"></a>

# Make zarrs from contours

Series images can be exported as zarrs and object groups in PyReconstruct can be exported as labels, which can be viewed in Neuroglancer.


## Prepare your series

**Check the series images.** Make sure the jser file points to a valid directory containing the series images (tif, jpg, zarr, etc). You can change the image directory in PyReconstruct by going to `Series` → `Images` → `Change image dir` in the menu.

**Add objects to groups.** Object groups in PyReconstruct can be converted to labels in zarrs. Assign objects in PyReconstruct to an object group by opening the object list (Ctrl/Cmd O). Right click on each object and add to a group. For example, select all dendrites, right click, and assign to a new group named "dendrites". 


## Export to zarr

The command to export to zarr is `ng-create-zarr`. View its options and arguments by passing the `--help` flag:

    #conda activate pyrecon_dev  # make sure the environment is active
    ng-create-zarr --help

This command takes a single argument, the filepath to the jser file you would like to export as a zarr, and accepts multiple options.

For example, the following command exports a series in `my_series.jser` to zarr and creates labels for all objects in the group `dendrites`.

    ng-create-zarr ~/zarr_me_up_scottie/my_series.jser --groups dendrites

You can also export multiple groups, for example, `dendrites` and `spines`, assuming the groups exist in the jser file.

    ng-create-zarr ~/zarr_me_up_scottie/my_series.jser --groups dendrites spines

Omitting the `--groups` flag will produce a zarr that only includes the series images.


### Change default padding

`ng-create-zarr` will export a zarr delimited by a bounding box that includes all objects in each of the specified groups. The zarr will contain as many sections as the groups appear on.

When tracing, contours are generally drawn along the middle of the plasma membrane, and simply setting the maximum x and y of the zarr based on the contours alone would result in a zarr with objects whose membranes are cut off. 

To get around, a 50-pixel padding is added by default to the maximum x and y to make sure membranes are export to the zarr in their entirety.

The default padding can be changed with the `--padding` flag:

    # Increase padding to 100 px
    ng-create-zarr ~/zarr_me_up_scottie/my_series.jser --groups dendrites spines --padding 100
    
    # Remove padding completely
    ng-create-zarr ~/zarr_me_up_scottie/my_series.jser --groups dendrites spines --padding 0


### Change default voxel magnification

Voxel dimension in z is determined by the section thickness of the series, and by default, `ng-create-zarr` will export a zarr with a voxel magnification of 0.008 μm in x and y. This can be changed by using the `--mag` flag:

    # Export a zarr with voxels at 0.004 x 0.004 μm in x and y
    ng-create-zarr ~/zarr_me_up_scottie/my_series.jser --groups dendrites spines --mag 0.004


<a id="orge844d0d"></a>

# Use TOML for config

<blah&#x2026;>


<a id="orgaea3414"></a>

# View zarrs in Neuroglancer

<blah blah blah&#x2026;>

