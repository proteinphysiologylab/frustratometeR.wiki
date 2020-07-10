### This example introduces in the calculation of frustration and the outputs provided for the analysis.

### Load the frustratometeR library

`library(frustratometeR)`

Calculate the frustration of a structure to be downloaded from the _PDB_. If you have the structure, you can indicate its path with the _PdbFile_ parameter. The calculation mode (**configurational**, **mutational** or **singleresidue**) can be indicated. The results are stored in _ResultsDir_. In addition, graphics may or may not be generated and stored at the output folder with the _Graphic_ parameter. On the other hand, if you want to analyse only one chain (in case of multimeric structures), the chain to be used can be indicated with the _Chain_ parameter.

`Pdb=calculate_frustration(PdbID="1n0r", Modes = "configurational", ResultsDir = "home/Results/")`


## Visualizations:

### Density of local frustration in a sphere of 5A for each residue of the structure.
The graph can be made in this way, taking the frustrated PDB object as a parameter. It can also be done for a specific chain.

`plot_5Andens(Pdb)`

![5Adens](https://github.com/proteinphysiologylab/frustratometeR/blob/master/WikiImages/1n0r_configurational.png_5Adens.png?raw=true)

### Proportion of density of local frustration in a sphere of 5A for each residue in the structure.
The graph can be made in this way, taking the frustrated PDB object as a parameter. It can also be done for a specific chain.

`plot_5Adens_proportions(Pdb)`

![5AdensProportion](https://github.com/proteinphysiologylab/frustratometeR/blob/master/WikiImages/1n0r_configurational_5Adens_around.png?raw=true)

### Contact map between structure residues with their respective frustration
The graph can be made in this way, taking the frustrated PDB object as a parameter. It can also be done for a specific chain.

`plot_contact_map(Pdb)`

![ContactMap](https://github.com/proteinphysiologylab/frustratometeR/blob/master/WikiImages/1n0r_configurational_map.png?raw=true)

### Pymol representation of the three-dimensional structure with its respective contacts.
The graph can be made in this way, taking the frustrated PDB object as a parameter. It can also be done for a specific chain. The contacts are represented with continuous lines (short or long) or dotted (water-mediated) and with different colours, in green (minimally frustrated) and red (highly frustrated). Neutral contacts are not shown (they are just too many!!).

`view_frustration_pymol(Pdb)`

![pymol](https://github.com/proteinphysiologylab/frustratometeR/blob/master/WikiImages/1n0r_pymol_configurational.png?raw=true)



