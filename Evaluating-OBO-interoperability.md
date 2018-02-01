The page documents the execution of the scripts made available by this project to evaluate OBO interoperability. All top-level scripts are located in the `scripts/` directory and have file names that are prefixed with a number to indicate the order of execution. **Please run the scripts in the order in which they are numbered (and in which they are introduced below).** Doing otherwise will likely result in execution failure. 

Important notes about the scripts:
* **Absolute paths must be used for all script parameters that require a file path**
* The top-level scripts in this project generate and subsequently invoke other scripts

## System requirements
Please ensure all system requirements have been installed before proceeding. See the [System Requirements](https://github.com/UCDenver-ccp/obo-ci/wiki/System-Requirements) page for details.

## Evaluation execution phases
1. [Setup](https://github.com/UCDenver-ccp/obo-ci/wiki/Setup-script)
2. [Download](https://github.com/UCDenver-ccp/obo-ci/wiki/Download-script)
3. [Determining which OBOs to process](https://github.com/UCDenver-ccp/obo-ci/wiki/Step-2:-Catalog-updated-ontologies)
4. [Classifying individual ontologies]()
5. [Classifying pairs of ontologies]()
6. [Cycle detection]()
