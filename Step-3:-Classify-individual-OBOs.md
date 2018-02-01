Classification of the individual ontology files is handled by the `scripts/3_classify_ontologies.sh` script. Running this script will result in the attempted classification of each ontology using both the ELK and HermiT reasoners. Run `./scripts/3_classify_ontologies.sh -h` to see usage instructions. 

*Note: This script will start one job per ontology per reasoner (it uses two different reasoners).*

```bash
./scripts/3_classify_ontologies.sh -d <work directory> \
                                   -m <maven> \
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
* `<code base directory>`: [ABSOLUTE PATH] Path to the base directory where this project has been downloaded.

#### Optional parameters
* `<run command>`: The command used to run the generated scripts. Default = '', but could be something like 'qsub', 'sbatch', etc.
* `<script header file>`: [ABSOLUTE PATH] Path to a file containing a header for the script, e.g. a Slurm header
  * `<job name>`: [OPTIONALLY USED IN HEADER] Job name; will replace JOB_NAME in header file.
  * `<email>`: [OPTIONALLY USED IN HEADER]  Email address to associate with a job; will replace YOUR_EMAIL in header file.
  * `<job log directory>`: [OPTIONALLY USED IN HEADER] Directory where job jogs will be placed; will replace JOB_LOG_DIRECTORY in header file.

