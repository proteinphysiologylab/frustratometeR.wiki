### In this example we will introduce the module to calculate changes in frustration because of mutations in the sequence/structure level.

FrustratometeR provides us with a tool that allows us to analyse the effect of point mutations on local frustration, both of complexes and of specific chains.

For this, the _mutate_res()_ function can be used, which for a specific residue (_Resno_), in a specific chain (_Chain_), will calculate the frustration for the 20 possible amino acid variants, including the one found in the structure. In addition, you must indicate the complete path where the structure is located and a working directory where the resulting table will also be stored.

_mutate_res()_ can use two methods:
* **Threading**: can be used for both complex and specific chain frustration.
* **Modeller**: currently it can be used for the frustration of specific chains because a modelling is performed from the sequence that, as a benefit, completes gaps.

What you want to calculate frustrated depends on _Split_, Split = TRUE specific chain, Split = FALSE full complex. This is important because frustration is different depending on the protein structure being in complex or isolated because the interacting partner offers extra contacts that change the local energetics. 

`mutate_res(PdbPath ="/home/Documents/1ihk.pdb",JobDir = "home/Documents/JobDir/",Modes = "configurational",Resno = 94, Chain = "A", Split = TRUE, Method = "Threading")`

### Having the resulting table we can obtain the following graphs:

For the configurational and mutational mode, for each contact established by the indicated residue, there is the local frustration of the same for the 20 amino acid variants. For this, parameters similar to _mutate_res()_ must be indicated, unlike the complete path of the obtained table.

`plot_mutate_res(PdbPath = "/home/Documents/1ihk.pdb", DataFile = "home/Documents/JobDir/FrustrationData/configurational_Res94.txt", Modes = "configurational",Chain = "A",Resno = 94, ResultDir = "home/Documents/JobDir/")`

![conf94](https://github.com/proteinphysiologylab/frustratometeR/blob/master/WikiImages/configurational_94.png?raw=true)

For the singleresidue mode, since it is not by contact, we can make a graph that shows the difference in frustration with respect to the native (in structure). To do this, you must indicate the full path of the directory where the obtained table or tables are for a remainder or several by running _mutate_res()_ in this mode. FrustratometeR is capable of graphing for more than one residue in this case.

`plot_delta_frus(PdbPath = "/home/Documents/1ihk.pdb", DataDir = "home/Documents/JobDir/FrustrationData/" , ResultDir = JobDir, Chain = "A")`

![sing94](https://github.com/proteinphysiologylab/frustratometeR/blob/master/WikiImages/Delta_frus.png?raw=true)


