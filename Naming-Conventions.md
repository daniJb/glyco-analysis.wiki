
### Naming Conventions and Neuromorph:

Glycogen_Analysis was developed as a tool to take data handled by Neuromorph for further analysis. [Neuromorph](https://neuromorph.epfl.ch/) is a set of tools designed to import, analyze, and visualize mesh models. It is recommended that datasets get processed in Neuromorph first, then analysed using Glycogen_analysis as a second step. For example, Neuromorph takes care of open mesh objects by creating an exact duplicate of all vertices of that object and then perform a close on the loose endings to close it up. This is important to acquire volume and surface area values for cells such as boutons and spines which glycogen_analysis implements and makes use of.


In addition to using Neuromorph to validate your dataset, it is highly recommended to have Neuromorph enabled in blender while using Glycogen_analysis.

Naming Conventions should be followed as mentioned in Neuromorph such as,  “axons”, “boutons”, “dendrites”, and “spines”. In addition, ‘Glycogen’ should be used as an object identifier for glycogens.
More information regarding naming conventions is mentioned in the [Neuromorph wiki page](http://wiki.blender.org/index.php/Extensions:2.6/Py/Scripts/Neuro_tool/Measurement).

