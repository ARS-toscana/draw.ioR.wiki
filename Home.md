## DrawioR

## Context
UML diagrams are very useful in explaining the relationship between different objects and in illustrating sequence of events

## Purpose
Draw.ioR is a set of functions (in the future a package) which aims to transform an excel file containing scripts and their I/O to an XML understood by the software draw.io (now reachable to [diagrams.net](https://www.diagrams.net/).
After importing to draw.io the diagram can be modified in a GUI very easily and exported as an image or HTML.
It is also possible to export for free the result in various formats which can be read by other diagramming software.

## Structure of input data
A dataset with one row per combination of dataset and folder with at le.st columns:
1. dataset_name: name of the dataset (should be a CSV)
2. step_producing_this_dataset: the step which generate this file
3. folder_where_the_datset_is_stored: folder name
4. input_datasets_for_the_step: list of dataset which are the inputs of the step in this row

In the future different structures may be supported

## Main parameters
- path: path of the CDV input dataset
- arrows_style: style of the arrow. Possible value defined in styles_and_parameters.
- steps_style: style of the scripts. Possible value defined in styles_and_parameters.
- datamodels_style: style of the datasets. Possible value defined in styles_and_parameters.
- direction: orientation of the diagram. TB = Top-Bottom, LR = Left-Right, RL = Right-Left

## Structure of output data
An XML file which can be save to disk using the command xml2::write_xml()

## Example

This example is [here](https://github.com/ARS-toscana/draw.ioR/tree/main/example1)

Input
```
dataset_name,step_producing_this_dataset,input_datasets_for_the_step,folder_where_the_datset_is_stored
interm_output_1,step_1_1,input1,
interm_output_2,step_1_2,input1 input2,
interm_output_3,step_2_1,interm_output_1 interm_output_2,
output_1,step_3_1,interm_output_2 interm_output_3,
output_2,step_3_2,interm_output_1 interm_output_3,
```

Command

```
# run the function
test_xml <- create_diagram(
  path = paste0(thisdir,"/index.csv"), 
  pages = 1, 
  arrows_style = c(arrow_style = "circle arrow"), 
  steps_style = c(cell_style = "circle"), 
  datamodels_style = c(cell_style = "yellow"), 
  direction = "TB"
)
```
The output can be loaded to [https://app.diagrams.net](https://app.diagrams.net), and here is the result

![image](https://user-images.githubusercontent.com/43318382/209109636-4c7bf611-09b1-437b-bec3-a3dbc6dafc98.png)

Other examples are available [here](https://github.com/ARS-toscana/draw.ioR).
