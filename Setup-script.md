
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