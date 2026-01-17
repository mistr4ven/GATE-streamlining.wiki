# Purpose
Since the visualisation of data is dependent on a) the data itself and b) on the information to be transferred, including a visualisation tool directly built into the postprocessing program would most likely have restricted user possibilities severely. Instead, a Jupyter Notebook template was created as a suggestion for analytical data visualisation.
Jupyter notebooks provide a powerful ground for interactive and browser-based visualizations using Python. This provides the possibility to code visualizations tailored to the user's needs, synergizing with the math step from postprocessing.

# Usage 
Open the `visualization` folder using either Jupyter Notebook or Jupyter Lab.

# Program behavior
## Template
The Jupyter notebook template created includes the following steps:
- Initializing a `bokeh` notebook allows for interactive plots. If the user does not plan to use `bokeh`, this can be skipped. 
- Defining the amount of files to be compared. This requires only an integer in the code to be changed by the user. 
- Creating text input fields for files and names, corresponding arrays as well as an input button. This allows for non-hardcoded, flexible input of files and names.
- Optional file path sanitization and loading the data. 
This requires only the visualisation code itself to be provided by the user.

## Example implementations
- **Histogram**: Distribution of values per slice. 
- **Histogram**: (Reverse) cumulative dose volume histograms. 
- **Pie chart**: An alternative approach to cumulative dose volumes. 
- **Lineprofile**: A lineprofile per slice including localization in the original image.
- **3D Map**: A $3D$ Map of one or multiple slices of the image.

 <details>
    <summary><h4>Histogram - value distribution</h4></summary>
<p>The visualization displays the simulation output as an image together with a histogram representing the value distribution of the currently selected slice. Slice navigation is controlled by a slider with direct numerical input, allowing synchronized scrolling through slices.
A dropdown menu enables switching between axial, coronal, and sagittal orientations. No normalization is applied to the image. As a result, color scales are not directly comparable between different slices or images. The primary purpose is to visualize the distribution within the selected slice itself.
One histogram is plotted for each input pair provided.
The histogram supports zooming, downloading the current line profile, and inspecting values via mouse hover.</p>
<p>The required input data consists of:</p>

- The image file (`.mhd`)
- A corresponding histogram file (`.npz`) generated during the simulation postprocessing step
</details>

<details>
    <summary><h4>Histogram - (R)CDV</h4></summary>
<p>The visualization presents the simulation output as an image, controlled by a slider with direct numerical input that synchronizes scrolling through the image slices. In addition, the relative and absolute CDVH of the simulation result are displayed.
A dropdown menu allows switching between axial, coronal, and sagittal orientations. A linear or logarithmic ColorMapper can be applied to the displayed images, scaling them relative to the global maximum of the respective image.  
Two notebooks were created for this purpose:<p>

1. For each input pair, the corresponding CDVHs are plotted next to the image.
2. All simulation result images are displayed side by side, with the corresponding histograms plotted together in a single figure (one plot for relative values and one for absolute values).

<p>Both the image and the histograms support zooming, downloading the current plot, and inspecting values via mouse hover. Color bars describing the image scaling are included, and a legend is available for the overlaid plots.</p>
<p>The required input data consists of:</p>

- The image file (`.mhd`)
- A corresponding histogram file (`.npz`) generated during the simulation postprocessing step
</details>

<details> 
<summary><h4>Cumulative Dose as Pie Charts</h4></summary>
The visualization contains two annotated pie charts for each input image. The selected threshold value is controlled by a slider with direct numerical input and is applied uniformly to all corresponding charts.

The two pie charts represent:

1. The percentage of voxels in the image with values **greater than or equal to the threshold value** (absolute values).  
   Example: “10% have more than 5 Gy”.

2. The percentage of voxels in the image that contain **at least the dose value corresponding to a given threshold percentage of voxels** (relative values).  
   Example: “0.5% have at least 95% of the dose, corresponding to 5 Gy”.

All values are provided directly in the annotations of the pie charts.  
The required input data consists of:
- `.npz` file containing the corresponding data for each image, generated during the simulation postprocessing step
</details>

<details>
<summary><h4>Line Profile</h4></summary>
<p>The visualization displays the simulation output as an image together with the corresponding line profile of a selected slice and row. Both are controlled via sliders with direct numerical input, synchronizing scrolling through the image.
A dropdown menu allows switching between axial, coronal, and sagittal orientations. A line overlay indicates the position of the line profile within the image.
Image values are scaled using a logarithmic normalization (`LogNorm`) relative to the global maximum of the respective image. Optional features include:</p>

- A marker indicating the center voxel
- Logarithmic scaling of the y-axis

<p>The line profile is annotated with distances and a color legend. It supports zooming, downloading the current profile, and inspecting values via mouse hover.
All line profiles are displayed within the same image.
As metadata, the following values are provided for each image:</p>

- Value and coordinates of the global maximum
- Slice-wise maximum
- Row-wise maximum

The required input data consists of:

- image file (`.mhd`)
</details>

<details>
<summary><h4>3D Map</h4></summary>
<p>The visualization presents a 3D map composed of coronal slices derived from the provided `.mhd` file. Slices belonging to the same image are scaled to the image maximum to enable direct comparison.
Rotation, zooming, and downloading of the current view are supported.
Slices from the same input file are arranged in a single row, while different input files are stacked vertically to facilitate comparison across datasets.</p>
<p>The required input data consists of:</p>

- image file (`.mhd`)
</details>
