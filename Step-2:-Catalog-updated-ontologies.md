After all ontologies have been downloaded and pre-processed, the pipeline filters out ontologies that have not changed from the previous download. The `scripts/2_modified_ontologies_list_gen.sh` script compares the checksums of the recently downloaded ontology files with those of the previous download. If no change in checksums is observed for a given ontology then that ontology is excluded from further processing. The script generates a file containing a listing of the ontologies that have been updated since the previous download. The list file is then used as input for downstream scripts. Run `./scripts/2_modified_ontologies_list_gen.sh -h` to see usage instructions.

*Note: This script does not currently allow a header (and therefore cannot currently be submitted to a job scheduler). Its computational needs are very modest.*

```bash
./scripts/2_modified_ontologies_list_gen.sh -d <work directory> \
                                            -z <code base directory>
```

#### Required parameters
* `<work directory>`: [ABSOLUTE PATH] The directory where all generated/downloaded files will be stored.
* `<code base directory>`: [ABSOLUTE PATH] Path to the base directory where this project has been downloaded.