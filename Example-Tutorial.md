This example will introduce the frustratometeR package and the different analysis it allows to perform. 

## Load the frustratometeR library

library(frustratometeR)

# Calculate frustration for a structure to be downloaded from the PDB
Pdb=calculate_frustration(PdbID="1n0r", Modes = "configurational", ResultsDir = "home/Results/")

plot_5Andens(Pdb)

![5Adens](https://github.com/proteinphysiologylab/frustratometeR/tree/master/WikiImages/1n0r_configurational.png_5Adens.png)

plot_5Adens_proportions(Pdb)

![5AdensProportion](https://github.com/proteinphysiologylab/frustratometeR/tree/master/WikiImages/1n0r_configurational_5Adens_around.png)

plot_contact_map(Pdb)

![ContactMap](https://github.com/proteinphysiologylab/frustratometeR/tree/master/WikiImages/1n0r_configurational_map.png)

view_frustration_pymol(Pdb)

![pymol](https://github.com/proteinphysiologylab/frustratometeR/tree/master/WikiImages/1n0r_pymol_configurational.png)
