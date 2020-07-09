# FrustratometeR: An R package to calculate energetic local frustration in proteins

Energetic local frustration has been extensively linked to multiple functional aspects of proteins. The protein frustratometer has been present as a [web server](http://frustratometer.qb.fcen.uba.ar/) service since 2012, receiving more than 170 citations so far. Here we present, frustratometeR, a standalone R package that extends the set of analysis present at the web server together with brand new functionalities to help elucidate the role of local frustration in proteins function and dynamics. 

**Description:**

Given a PDB file and a frustration index type, several visualizations and pymol scripts are produced. Additionally the frustratometeR package can compute the frustration index distribution for all alternative amino acids for a given residue to evaluate the impact of point mutations in the structure. A module to analyze frustration change in Molecular Dynamics simulations is implemented. 

This standalone version of the frustratometer has long been expected by many users. The frustratometeR not only allows to perform frustration calculations locally but also extends its functionalities to study the impact of residue mutations and the mechanistic role of frustration during protein dynamics.