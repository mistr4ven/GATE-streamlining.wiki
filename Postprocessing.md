# Purpose
With modern AI, writing Python code and leveraging the power of libraries like `numpy` is easier than ever. Writing the operations, I/O and data handling can however still pose a daunting and/or time-consuming task. The focus of the postprocessing program lies in providing users a way to apply mathematical operations on simulation results in a way that removes overhead and therefore reduces programming effort, but does not limit functionality. To achieve this, a plug and play approach was implemented.
<details>
<summary>Transform step flowchart</summary>
[[/images/postproc1.jpeg]]
</details>

# Usage and program steps
## Usage
To run the postprocessing program, navigate to the corresponding project folder and run `postprocessing/main.py`. Please refer to the [Program Input](#program-input) section for input formats.
## Transform step 
> Transformations: Transformation operations modify the data but keep the `.mhd` file format.

The intent of the **transform** step is to apply operations to image data that preserve the `.mhd` file format and with this, the ’image’ aspect of the data. Benefits of the output created maintaining the `.mhd` file format include:
- Chaining multiple user-code snippets on one GATE simulation output, enabling recycling of already available code and encouraging modularity.
- Applying different transformations on the same input file, generating multiple results from one simulation.
This reduces the amount of MC simulations necessary if the desired data is obtainable from simulation output through mathematical steps. Furthermore, the need for data transformation can appear after the simulation (e.g. during data examination), requiring either transformations of the current data or a new simulation.
<details>
<summary>Code example</summary>

``` python
max_value = (49, 49, 49)

def crop_matrix(matrix, max_pos, target_size, new_center):

    start = [max(0, pos - (new_center - 1)) for pos in max_pos]
    end = [start[i] + size for i, size in enumerate(target_size)]
    for i in range(len(end)):
        if end[i] > matrix.shape[i]:
            end[i] = matrix.shape[i]
            start[i] = end[i] - target_size[i]
            start[i] = max(0, start[i])  

    return matrix[start[0]:end[0], start[1]:end[1], start[2]:end[2]]

def do_transform(image_array):
    target_size = (10, 99, 99)  
    new_center = 5              
    cropped_matrix = crop_matrix(image_array, max_value, target_size, new_center)
    print(cropped_matrix.shape)
    return cropped_matrix
```
</details>   

### Examples
Examples for operations during the transformation step are the application of kernels or filters, normalization, scaling the voxel values, cropping or rotating the image, padding, thresholding, mask application and resampling.
<details>
<summary>Transform step flowchart</summary>
[[/images/postprocTransform.jpeg]]
</details>
<details>
<summary>Transform steps chained</summary>
[[/images/transformExample1.jpeg]]
</details>
<details>
<summary>Transform steps split</summary>
[[/images/transformExample2.jpeg]]
</details>

## Math step
> Math: Math operations change the format of the data from the image format into the more general *.npz* format.

The intent of the **math** step is to transform image files (`.mhd`-format) into a file format better suited for further analysis, leading away from the image-aspect of the data. Using this program part, the user can apply any mathematical operation desired and obtains the data itself for further analysis and visualization.
<details>
<summary>Code example</summary>

``` python
def do_math(image_array):
    flat_array = image_array.flatten()
    num_bins = 10000
    bin_edges = np.linspace(np.min(flat_array), np.max(flat_array), num_bins + 1)
    histogram, _ = np.histogram(flat_array, bins=bin_edges)
    return {'histogram': histogram, 'bins': bin_edges}
```

</details>

### Examples
Examples for operations during the math step are cumulative dose volume histograms, feature extractions (e.g. radiomic features), voxel dose summation, binning, cluster analysis and spatial gradients.
<details>
<summary>Math step flowchart</summary>
[[/images/postprocMath.jpeg]]
</details>

# Program input
## Input options
Two possibilities for input are provided:
1. **Using a macro file**: XML macro files (XML Version 1.0, UTF-8 encoding) can be provided as a command line argument, containing the necessary input parameters. Please see the example section below for an example macro. 
2. **Using the visual interface**: A visual interface is available using PyQt5, allowing for manual parameter input. Drag and drop is provided for file paths. This interface is called when no macro file is given as a program parameter. The creation of a macro file directly from the interface inputs is supported.
## Input parameters - overview
As program input, following parameters need to be provided:
1. Transform data:
    - The file path of the image file on which the transform operation will be applied.
    - The python file in which the transform operation is defined. The function has to have the signature `do_transform(input`), where input is a numpy or image array (see below), and return the transformed image in the same format.
    - The file path the transformed output will be written to.
2. Math data:
    - The image file location on which the math operation will be applied.
    - The python file in which the math operation is defined. The function has to have the signature `do_math(input)`, where input is a numpy array, and return the data as a python dictionary.
    - The file path the transformed output will be written to.

> **Note**
> While the order of transform, then math steps is implemented as transformation then analysis, input arguments given during one input iteration are handled independently of each other. When using the visual interface, it is possible to input different files for transform and math during the same input iteration. If more iterations of one type are needed than of the other, empty strings should be provided as parameters in the macro file, no input in the interface for the type less common. If one part of the argument triplet is not provided for a step, this set of arguments will be skipped entirely.

# Program behavior
Please note that every substep is run **sequentially** to avoid I/O related errors.
## Transform options 
Two options to perform transform steps are available: with (default) and without temporary conversion into a *numpy* array. This is only important if:
- Selected operations are not possible in one of both cases (i.e. certain numpy operations)
- The transform could damage the metadata or other information in the input image.
In necessary cases, please replace `transform_np` with `transform_image` in `postprocessing/main.py`
<details>
    <summary> Numpy/image code </summary>

```  python
# using numpy (default)
if all(transform_arguments[key] != ('' and "" and None) for key in ['Transform_input_file', 'Transform_operations_file', 'Transform_output_file']):
    transform_np(transform_arguments)
# using the image data
if all(transform_arguments[key] != ('' and "" and None) for key in ['Transform_input_file', 'Transform_operations_file', 'Transform_output_file']):
    transform_image(transform_arguments)
``` 
</details>

<details>
<summary>Visual input interface</summary>
[[/images/postprocInput.jpeg]]
</details>
<details>
<summary>Example macro file</summary>   

```xml  
<?xml version='1.0' encoding='UTF-8'?>
<?xml version='1.0' encoding='UTF-8'?>
<NUK-Macro>
  <global_amount type="metadata" amount="1"/>
  <branch type="branch">
    <element type="element" input_file="path" opfile="path" output_file="path"/>
    <element type="element" input_file="path" opfile="path" output_file="path"/>
  </branch>
</NUK-Macro>
```
</details>
