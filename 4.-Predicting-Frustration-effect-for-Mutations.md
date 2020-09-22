### In this example we will introduce the module to calculate changes in frustration because of mutations in the sequence/structure level.

FrustratometeR provides us with a module that allows us to analyse the effect of point mutations on local frustration, both complexes or specific chains.

For this, the _mutate_res()_ function can be used. It will calculate the frustration for the 20 possible amino acid variants, including the one found in the structure for a specific residue (_Resno_) in a specific chain (_Chain_). In addition, you must indicate the complete path where the structure is located and a working directory where the summary table will be stored.

_mutate_res()_ can use two modes to generate the aminoacid variant:
* **Threading**: can be used for both complex and specific chain frustration.
* **Modeller**: currently it can be used for the frustration of specific chains because a modelling is performed from the sequence that, as a benefit, completes gaps.

The threading mode only changes the aminoacid identity but does not apply any change to the backbone structures. The modeller mode generates a modeller homology model based on the native structure and hence a small energetic minimisation of the structure is performed. 

In case of a multimeric protein structure you can decide if to frustrate a specific chain or the entire complex upon the mutation is made.  _Split_, Split = TRUE specific chain, Split = FALSE full complex. This is important because frustration is different depending on the protein structure being in complex or isolated because the interacting partner offers extra contacts that change the local energetics. 

`mutate_res(PdbPath ="/home/Documents/1ihk.pdb",JobDir = "home/Documents/JobDir/",Modes = "configurational",Resno = 94, Chain = "A", Split = TRUE, Method = "Threading")`

### Visualisations:
The configurational and mutational modes are contact specific. Every time we mutate a residue, we can change the frustration values for the native contacts, some contacts may disappear and new ones can be established as well. To summarise what happens when we mutate a certain residue by all alternative aminoacids we generate specific visualisations. For this, the function receives the same parameters as the _mutate_res()_ function. The complete path to the summarised results in the calculation process have to be included as well. 

`plot_mutate_res(PdbPath = "/home/Documents/1ihk.pdb", DataFile = "home/Documents/JobDir/FrustrationData/configurational_Res94.txt", Modes = "configurational",Chain = "A",Resno = 94, ResultDir = "home/Documents/JobDir/")`

![conf94](https://github.com/proteinphysiologylab/frustratometeR/blob/master/WikiImages/configurational_94.png?raw=true)

For the singleresidue mode, since it is not by contact, we can make a graph that shows the difference in frustration with respect to the native (in structure). To do this, you must indicate the full path of the directory where the obtained table or tables are for a remainder or several by running _mutate_res()_ in this mode. FrustratometeR is capable of graphing for more than one residue in this case.

`plot_delta_frus(PdbPath = "/home/Documents/1ihk.pdb", DataDir = "home/Documents/JobDir/FrustrationData/" , ResultDir = JobDir, Chain = "A")`

![sing94](https://github.com/proteinphysiologylab/frustratometeR/blob/master/WikiImages/Delta_frus.png?raw=true)


