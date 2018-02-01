# Overview
This project contains code to run various analyses focused on evaluating the interoperability of the [Open Biomedical Ontologies](http://obofoundry.org) (OBOs). Classification of all OBOs is attempted using OWL Reasoners on both an individual basis to gauge intra-ontology consistency as well as on a pairwise basis to gauge as a first step towards validating inter-ontology consistency. This project has been under active development since December 2017.

# Using this project
The top-level scripts in this project generate scripts to setup, download, and process the OBOs. Script parameters allow for easy adjustment depending on your processing environment as the generated scripts can easily be formulated for common job schedulers, e.g. Slurm, Torque, etc. 
  * For a list of system requirements, please see [System Requirements](https://github.com/UCDenver-ccp/obo-ci/wiki/System-Requirements)
  * For details on how to run the OBO analysis, please see [Evaluating OBO interoperability](https://github.com/UCDenver-ccp/obo-ci/wiki/Evaluating-OBO-interoperability)
