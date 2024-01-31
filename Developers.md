The developer version in PyReconstruct integrates tracing contours with ongoing machine-guided segmentation efforts in our lab. You can export images and contours via the command line as labeled zarrs that can be viewed in [Neuroglancer](https://github.com/google/neuroglancer), which is included.

Currently, the developer version is available in Linux/macOS, but can be run through WSL (Windows Subsystem for Linux) in Windows 11.


# Table of Contents

1.  [Set up / install](#org896c582)
2.  [Launch PyReconstruct](#org6d368b1)
3.  [Make zarrs from contours](#org4910c4c)
4.  [View zarrs in Neuroglancer](#org1ad1779)
5.  [Use TOML for config](#orgb47f7b9)


<a id="org896c582"></a>

# Set up / install

Make sure you have `git`, `make`, and `conda` before setting up this version of PyReconstruct.

Clone the repo and change your working directory:

    git clone https://github.com/synapseweb/PyReconstruct
    cd PyReconstruct/dev

Take a look at the Makefile options:

    make

Create the environment:

    make env

(You can change the default name of the virtual environment by changing `ENV_DIR` in the `Makefile` before running `make env`.)

`link_shell.sh`, which is executed when making the environment, adds commands, modifies pre- and post-environment activation hooks, and amends `sys.path` to include the repo root. To check that these scripts were linked properly during the process of making the environment, we have included a simple test command, which should produce output to the terminal. Test it by running the following:

    conda activate pyrecon_dev
    yas-queens

Should the above fail, make sure the virtual environment is activated and manually source the script:

    conda activate pyrecon_dev
    ENV_DIR=$CONDA_PREFIX source link_shell.sh

Finally, re-run the test command above.


<a id="org6d368b1"></a>

# Launch PyReconstruct

Make sure the virtual environment is activated and launch PyReconstruct:

    conda activate pyrecon_dev
    PyReconstruct

(Note: `PyReconstruct` is also aliased to `pyrecon` and `pr`.  `make env` will not overwrite aliases already present in your terminal.)


<a id="org4910c4c"></a>

# Make zarrs from contours

Series images can be exported as zarrs and PyReconstruct object groups can be exported as labels. The resulting zarr can then be viewed in Neuroglancer.


## Prepare your series

**Check your series images.**

Make sure your jser file points to a valid directory containing series images (tif, jpg, zarr, etc). You can change the image directory in PyReconstruct by going to `Series` → `Images` → `Change image dir` in the menu.

You can also set the image directory directly in the jser, for example, with the json command line tool `jq`:

    example_series=~/my_series.jser
    temp_file=$(mktemp)
    jq '.series.src_dir = "~/new_image_dir"' $example_series > $temp_file
    mv $temp_file $example_series

**Add objects to groups.**

Object groups in PyReconstruct can be converted to labels in zarrs. Assign objects in PyReconstruct to an object group by opening the object list (Ctrl/Cmd O). Right click on each object and add to a group. For example, select all dendrites, right click, and assign to a new group named "dendrites".


## Export to zarr

The command to export to zarr is `ng-create-zarr`. View its options and arguments:

    ng-create-zarr --help

This command takes a single argument, the filepath to the jser, and accepts multiple options.

For example, the following exports `my_series.jser` to zarr and creates a label for all objects in the group `dendrites`.

    ng-create-zarr ~/zarr_me_up_scotty/my_series.jser --groups dendrites

You can also export multiple groups as labels, assuming the groups exist in the jser file.

    ng-create-zarr ~/zarr_me_up_scotty/my_series.jser --groups dendrites spines

Omitting the `--groups` flag will produce a zarr with no labels.


### Specify output path

By default, the zarr will be exported to the directory containing the jser and named according to its window, in other words, its bounding box: `data-<window>`.

You can specify an output path with the `--output` flag:

    # Name zarr "my_zarr" and place in home diectory
    ng-create-zarr ~/zarr_me_up_scotty/my_series.jser --groups dendrites --output ~/my_zarr


### Change default padding

`ng-create-zarr` will export a zarr delimited by a bounding box that includes all objects in each of the specified groups. The zarr will contain as many sections as the objects appear on.

Contours are generally drawn along the middle of the plasma membrane, and creating a bounding box based on the contours alone would result in a zarr with partial membranes. To get around this, a 50-pixel padding is added around group objects.

<p align="center">

<img src="assets/padding-example.png" width="500px">

</p>

The default padding can be changed with the `--padding` flag:

    # Increase padding to 100 px
    ng-create-zarr ~/zarr_me_up_scotty/my_series.jser --groups dendrites spines --padding 100
    
    # Remove padding completely
    ng-create-zarr ~/zarr_me_up_scotty/my_series.jser --groups dendrites spines --padding 0


### Change default voxel magnification

Voxel dimension in z is determined by the section thickness of the series, and by default, `ng-create-zarr` will export a zarr with a voxel magnification of 0.008 μm in x and y. This can be changed with the `--mag` flag:

    # Export a zarr with voxels at 0.004 x 0.004 μm in x and y
    ng-create-zarr ~/zarr_me_up_scotty/my_series.jser --groups dendrites spines --mag 0.004


<a id="org1ad1779"></a>

# View zarrs in Neuroglancer

To view your exported zarr, Neuroglancer has been bundled with the developer version of PyReconstruct:

    ng-view-zarr my_series.zarr

Once generated, the link can be opened in your browser. Do not close the interactive python session until you're done viewing the zarr.


<a id="orgb47f7b9"></a>

# Use TOML for config

Coming soon&#x2026;

