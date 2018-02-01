The page documents the execution of the scripts made available by this project to evaluate OBO interoperability. All top-level scripts are located in the `scripts/` directory and have file names that are prefixed with a number to indicate the order of execution. **Please run the scripts in the order in which they are numbered (and in which they are introduced below).** Doing otherwise will likely result in execution failure. 

Important notes about the scripts:
* **Absolute paths must be used for all script parameters that require a file path**
* The top-level scripts in this project generate and subsequently invoke other scripts

## System requirements
Please ensure all system requirements have been installed before proceeding. See the [System Requirements](https://github.com/UCDenver-ccp/obo-ci/wiki/System-Requirements) page for details.

## Evaluation execution phases
0. [Setup](https://github.com/UCDenver-ccp/obo-ci/wiki/Step-0:-Setup)
1. [Download](https://github.com/UCDenver-ccp/obo-ci/wiki/Step-1:-Download)
2. [Determining which OBOs to process](https://github.com/UCDenver-ccp/obo-ci/wiki/Step-2:-Catalog-updated-ontologies)
3. [Classifying individual ontologies](https://github.com/UCDenver-ccp/obo-ci/wiki/Step-3:-Classify-individual-OBOs)
4. [Classifying pairs of ontologies](https://github.com/UCDenver-ccp/obo-ci/wiki/Step-4:-Classifying-OBO-pairs)
5. [Cycle detection](https://github.com/UCDenver-ccp/obo-ci/wiki/Step-5:-Detecting-cycles-in-individual-OBOs)
