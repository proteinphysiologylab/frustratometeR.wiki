### This example will present the analysis of frustration along molecular dynamics.

FrustratometeR allows us to analyze frustration along a dynamic. To do this, previously from a dynamic, the structure of the N frames must be obtained separately and placed in a directory. Subsequently (optional), a vector must be created that contains the names of the structures in the desired order:

`OrderList<-c()`
`for (i in 1:30) {`
  `OrderList<-c(OrderList,paste("pdb",i,".pdb",sep = ""))`
`}`

In this example we have 30 structures called pdb [i] .pdb, where i goes from 1 to 30. Therefore, FrustratometeR will use this order to provide the results.


Now, the dynamic for which we will indicate the full path of the directory where the structures are located (PdbDir), the order in which they will be analyzed (OrderList, optional), the number of the residue to analyze (Resno), its chain will be frustrated (Chain) and other parameters associated with frustration such as (Modes) mode:

`dynamicdynamic_frustration(PdbDir = "/home/Documents/Dynamic/",OrderList = OrderList,Modes = "configurational", Resno = 47, GIFs = FALSE ,ResultsDir = ResultDir,"/home/Documents/Results/")`

## The following results are obtained from the previous execution

FrustratometeR returns for each frame of molecular dynamics the results described for the `calculate_frustration()` function.

In addition, it gives us gifs of the local frustration ratio (sphere 5A) of each residue and contact map, showing the variation of frustration throughout the dynamics by analyzing its frames:

`gif_5adens_proportions(PdbDir = "/home/Documents/Dynamic/" ,OrderList = OrderList, Modes = "configurational")`

![gif_5Adens](https://github.com/proteinphysiologylab/frustratometeR/blob/master/WikiImages/5Adens_proportions_configurational.gif?raw=true)

`gif_contact_map(PdbDir = "/home/Documents/Dynamic/" ,OrderList = OrderList, Modes = "configurational")`

![Gif_ContactMap](https://github.com/proteinphysiologylab/frustratometeR/blob/master/WikiImages/contactMap_configurational.gif?raw=true)


