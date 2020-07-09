This example will introduce the frustratometeR package and the different analysis it allows to perform. 

## Load the frustratometeR library

library(frustratometeR)

# Calculate frustration for a structure to be downloaded from the PDB
Pdb=calculate_frustration(PdbID="1n0r", Modes = "configurational", ResultsDir = "home/Results/")

plot_5Andens(Pdb)
![Scaffold](https://github.com/proteinphysiologylab/frustratometeR/master/WikiImages/Scaffold.png)
plot_5Adens_proportions(Pdb)
![Scaffold](https://github.com/proteinphysiologylab/frustratometeR/master/WikiImages/Scaffold.png)
plot_contact_map(Pdb)
![Scaffold](https://github.com/proteinphysiologylab/frustratometeR/master/WikiImages/Scaffold.png)
view_frustration_pymol(Pdb)
![Scaffold](https://github.com/proteinphysiologylab/frustratometeR/master/WikiImages/Scaffold.png)
