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

On the other hand, it offers us the Frustra Movie that allows us to see localized changes in frustration by directly observing the three-dimensional structure. To do this initially, the script [ResultDir] /FrustraMovie/representations_configurational.pml must be opened with Pymol, which will load each frame to adjust the viewing angle. When you have chosen it, run the script [ResultDir] /FrustraMovie/GenerateMovie_configurational.pml which will create the movie that you can store as a gif:

![Frustra_movie](https://github.com/proteinphysiologylab/frustratometeR/blob/master/WikiImages/movie.gif?raw=true)

Furthermore, it allows us to analyze the frustration variations of the contacts formed by the specific residue throughout the entire molecular dynamics. For the configurational and mutational mode we have:

![Specific_residueConf](https://github.com/proteinphysiologylab/frustratometeR/blob/master/WikiImages/specificresidueconf.png?raw=true)

For single-residue we have the variation of the Frustration Index of a specific residue along the molecular dynamics:

![Specific_residueSingle](https://github.com/proteinphysiologylab/frustratometeR/blob/master/WikiImages/dynamic_IndexFrustration_singleresidue_Res47.png?raw=true)

