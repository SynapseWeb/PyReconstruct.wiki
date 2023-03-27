# Launching PyReconstruct


## After automated installation

If you followed the steps above to automatically install dependencies, start PyReconstruct by finding your operating system's `run` script in the `launch` subdirectory of your local repository.

You can right-click on this file and make a shortcut/alias, which can be placed anywhere on your machine. (Do not move the actual launch script itself, only the shortcut.)


## After manual installation

If you installed PyReconstruct manually, refer to the instructions above that outline dependency installation. If you are using a virtual environment, activate it and run the following command: `python src/PyReconstruct.py`


<a id="the-main-window"></a>

# The main window

When you first open PyReconstruct, you will see a welcome image over a black field. This is the **main window** and where the majority of your time will be spent. The various parts of the main window are outlined in the figure below.

![img](assets/main_window_labeled.png "img")

Note: PyReconstruct leverages your operating system's default look and feel, which means PyReconstruct's user interface (the app's look) will differ slightly depending on what kind of machine you are using.


## Tools palette

There are 6 tools available in the **tools palette** located on the right side of the main window. Each tool can be accessed by clicking or through a keyboard shortcut:

1.  Pointer / select (`P`)
2.  Pan / Zoom (`Z`)
3.  Knife (`K`)
4.  Closed trace (`C`)
5.  Open trace (`O`)
6.  Stamp (`S`)

Hovering over each tool reveals its name and shortcut.

(Note: `Shift-L` will move the tool palette, the brightness/contrast, and the change section buttons to the other side of the main window, which left-handed users might find useful when reconstructing on a tablet.)


## Trace palette

Trace attributes can be quickly accessed through the **trace palette**, a set of 20 user-defined attributes at the bottom of the main window. Each trace palette item can be changed by right-clicking and editing its attributes. The name of the currently selected trace attributes appears above the trace palette.

To make a trace palette item active, left-click on it or press a number on the keyboard. (`1` through `0` will select each of items 1-10. `Shift-1` through `Shift-0` will select items 11-20.)

(Note: You can also edit a trace items attributes quickly, by pressing `Ctrl` + the item's corresponding number. For example, `Ctrl-1` will open the edit attributes menu for the first trace item. `Ctrl-Shift-1` will open the trace attributes for the eleventh item.)


<a id="starting-a-new-series"></a>

# Starting a new series

The only requirement to start a new series is a set of images which can be in a variety of formats (TIFF, JPEG, PNG, BMP, etc.)

(Note: All series and trace files will be placed in the folder that contains your images. These files can be moved later.)

1.  Place your images in a folder somewhere on your local machine.
2.  Open PyReconstruct.
3.  To start a new series, in the menu bar `File` → `New` or simply `Ctrl-N`.
4.  Select the images you would like to include in your series.
5.  Enter a series name.
6.  Enter a calibration value (default = 0.00254 μm/px).
7.  Enter a section thickness (default = 0.055 μm).
8.  Center the view by pressing `Home`.


<a id="movements"></a>

# Movements

We'd like to minimize the amount of time a user spends moving the cursor to and from the tool and trace palettes while tracing. In many cases, keyboard shortcuts allow the user to access options quickly. We have also taken advantage of the fact that most modern mice have multiple buttons.

**Centering the image** can be done by pressing the `Home` key.

**Moving around the image** (panning and zooming) can be done in several ways.

1.  Selecting the pan/zoom tool (accessed in the tool palette or by pressing `Z`):
    -   Panning: Hold down `left mouse button` and move cursor.
    -   Zooming: Hold down `right mouse button` and move cursor up and down.

2.  In any tool mode (in other words, without the pan/zoom tool selected):
    -   Panning: Hold down `middle mouse button` and move cursor.
    -   Zooming: Press and hold `Ctrl` while scrolling the mouse wheel.

3.  For touchscreen computers, use two fingers to pan and zoom (in any tool mode).

**Moving to another section** can also be done in several ways.

1.  Scrolling the mouse wheel.
2.  `Ctrl-G` ("G" for "go to"), which will prompt you for a section number.
3.  In the menu bar, `Section` → `Go to section`.

**Trace visibility** can be toggled.

1.  `H` will hide all traces. Pressing `H` again will unhide traces. (A red outline indicates the hide trace option is turned on. You can scroll through the series while traces are hidden.)
2.  `A` will show all traces. Pressing `A` again will toggle this. (A green outline indicates the all traces feature is turned on.)


<a id="your-first-object"></a>

# Your first object


## Tracing an object

1.  Select a trace palette item by clicking on it or pressing a number.

2.  Right-click on it to edit its attributes.

3.  Change the item's attributes and click `OK`.

4.  To trace a closed object, select the closed trace tool in the tool palette (or press `C` for "closed").

5.  Press and hold the `left mouse button` while tracing the contour of an object.

6.  Release the `left mouse button` to finish the trace.

7.  To draw a polygon, click multiple points along an object and finish by right-clicking.

There are three different tools to create traces:

1.  Closed Trace (`C`): this tool will create a closed polygon (keeping only the exterior)

2.  Open Trace (`O`): this tool will create an open polyline

3.  Stamp (`S`): this tool will create a trace the shape as displayed on the palette. The trace is centered on the mouse, and its size can be changed by modifying its radius through the trace palette.

The Knife tool (`K`) can be used to trim traces. This can only be done on **one selected trace** at a time.

Remember, you can pan and zoom while tracing without changing to the pan/zoom tool.

Note: Legacy Reconstruct had separate polygon and pencil tools, which in PyReconstruct have been collapsed into a single tool. To draw a polygon, simply click points while tracing. To draw using the pencil, simply click and hold while tracing. These actions also work for open traces.


## Merging traces

Multiple traces with the same name can be merged into a single trace by pressing `Ctrl-M`.


## Selecting / deselecting the object

When you're done tracing, the trace will be selected, which is visually cued by highlighting. To deselect the trace, left-click it. To re-select it, left-click again.


## Editing a trace's attributes

With the trace selected, right-click on it. This will open a menu with options. Clicking on `edit trace attributes` will allow you to change the attributes of all selected traces. You can also access the attributes of all traces selected on a section with `Ctrl-E` ("E" for "edit").


## Moving the trace

Like in legacy Reconstruct, selected traces can be moved by using the arrow keys. (Minor adjustments are made by holding down `Ctrl` while pressing the arrow keys.)

In PyReconstruct, you can also left-click and drag selected traces around the field without the need to use the arrow keys.


## Undo / redo

Undo an action with `Ctrl-Z` and redo the action with `Ctrl-Y`.


<a id="exiting"></a>

# Exiting

Exiting PyReconstruct can be done through `File` → `Quit` or `Ctrl-Q`. You will be given the option to save your changes on exit.

(Note: If, for some reason, PyReconstruct or your computer crashes, the data created during the previous session will be saved in a hidden folder in your working directory. The next time you launch PyReconstruct, you will be asked if you would like to incorporate the previously unsaved data.)
