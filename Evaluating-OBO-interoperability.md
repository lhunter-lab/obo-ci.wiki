The page documents the execution of the scripts made available by this project to evaluate OBO interoperability. All top-level scripts are located in the `scripts/` directory and have file names that are prefixed with a number to indicate the order of execution. **Please run the scripts in the order in which they are numbered (and in which they are introduced below).** Doing otherwise will likely result in execution failure. 

Important notes about the scripts:
* **Absolute paths must be used for all script parameters that require a file path**
* The top-level scripts in this project generate and subsequently invoke other scripts

## System requirements
Please ensure all system requirements have been installed before proceeding. See the [System Requirements](https://github.com/UCDenver-ccp/obo-ci/wiki/System-Requirements) page for details.

## Evaluation execution phases
1. Setup
2. Download
3. Determining which OBOs to process
4. Classifying individual ontologies
5. Classifying pairs of ontologies
6. Cycle detection

## Setup
The setup phase of this project involves obtaining a list of available Open Biomedical Ontologies, as well as installing some required Java libraries, and creating a skeleton directory structure. To run the setup phase, execute the `./scripts/0_setup.sh` script. Run `./scripts/0_setup.sh -h` to see usage instructions.

```bash
./scripts/0_setup.sh -d <work directory> \
                     -m <maven> \
                     -j <jq> \
                     -z <code base directory> \
                     -k <run command> \
                     -a <script header file> \
                     -n <job name> \
                     -e <email> \
                     -y <job log directory>
```

#### Required parameters
* `<work directory>`: [ABSOLUTE PATH] The directory where all generated/downloaded files will be stored.
* `<maven>`: [ABSOLUTE PATH] The path to the Apache Maven command.
* `<jq>`: [ABSOLUTE PATH] The path to the jq command (https://stedolan.github.io/jq/).
* `<code base directory>`: [ABSOLUTE PATH] Path to the base directory where this project has been downloaded.

#### Optional parameters
* `<run command>`: The command used to run the generated scripts. Default = '', but could be something like 'qsub', 'sbatch', etc.
* `<script header file>`: [ABSOLUTE PATH] Path to a file containing a header for the script, e.g. a Slurm header
  * `<job name>`: [OPTIONALLY USED IN HEADER] Job name; will replace JOB_NAME in header file.
  * `<email>`: [OPTIONALLY USED IN HEADER]  Email address to associate with a job; will replace YOUR_EMAIL in header file.
  * `<job log directory>`: [OPTIONALLY USED IN HEADER] Directory where job jogs will be placed; will replace JOB_LOG_DIRECTORY in header file.



