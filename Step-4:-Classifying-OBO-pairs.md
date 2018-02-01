Classification of pairs of ontology files is a first step towards evaluating the global interoperability of the OBOs. This classification step is handled by the `scripts/4_classify_ontology_pairs.sh` script. Running this script will result in the attempted classification of each pair of OBO files using both the ELK and HermiT reasoners. Run `./scripts/4_classify_ontology_pairs.sh -h` to see usage instructions. 

*Note: This script will start one job per ontology pair per reasoner (it uses two different reasoners). At the time of this writing there are ~160 OBO files.  160 choose 2 = 12,720 runs per reasoner;  12,720 \* 2 reasoners = 25,520 runs.*

```bash
./scripts/4_classify_ontology_pairs.sh -d <work directory> \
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

