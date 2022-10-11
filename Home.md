## CreateSpells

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
