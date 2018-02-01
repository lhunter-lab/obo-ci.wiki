The download script downloads all available Open Biomedical Ontology OWL files. Following download, all import statements are resolved for each ontology and a md5 checksum is computed on the resultant OWL file. This checksum will be used by the next script to determine if the downloaded file represents an update to the ontology. To run the download phase, execute the `./scripts/1_download_ontologies.sh` script. Run `./scripts/1_download_ontologies.sh -h` to see usage instructions.

*Note: this script will start one download process per ontology.*

```bash
./scripts/1_download_ontologies.sh -d <work directory> \
                                   -m <maven> \
                                   -c <md5sum> \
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
* `<md5sum>`: [ABSOLUTE PATH] The path to the md5sum command.
* `<code base directory>`: [ABSOLUTE PATH] Path to the base directory where this project has been downloaded.

#### Optional parameters
* `<run command>`: The command used to run the generated scripts. Default = '', but could be something like 'qsub', 'sbatch', etc.
* `<script header file>`: [ABSOLUTE PATH] Path to a file containing a header for the script, e.g. a Slurm header
  * `<job name>`: [OPTIONALLY USED IN HEADER] Job name; will replace JOB_NAME in header file.
  * `<email>`: [OPTIONALLY USED IN HEADER]  Email address to associate with a job; will replace YOUR_EMAIL in header file.
  * `<job log directory>`: [OPTIONALLY USED IN HEADER] Directory where job jogs will be placed; will replace JOB_LOG_DIRECTORY in header file.