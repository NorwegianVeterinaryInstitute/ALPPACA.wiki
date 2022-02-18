# Usage and configuration file description

## Usage

ALPPACA is a pipeline currently located on the SAGA cluster, within the Norwegian Veterinary Institute project folder:

`/cluster/project/nn9305k/vi_src/ALPPACA`

ALPPACA is written for ease of use. Therefore, the only thing you need to do is to copy the `main.config` file in the above folder to your own work folder. There, make the necessary changes in the config file (described below, do NOT alter any files in the `vi_src/ALPPACA` folder!). To run the pipeline, type in the following (it is recommended to run the pipeline inside `screen` mode):

```
/cluster/project/nn9305k/vi_src/ALPPACA/alppaca.sh main.config outdir
```

The output directory will be created for you at the location you specify.

## Configuration file description
The configuration file contains all the necessary options to consider before running the pipeline.

### Input parameters
* **params.type**: This is the option that decides which method you want to use, either `core`, `reads`, or `assembly`.
    + Core: Core gene phylogeny, no recombination removal (Main program: _Panaroo_)
    + Reads: Map reads to reference, and run core genome phylogeny (Main program: _Snippy_)
    + Assembly: Core genome phylogeny from assemblies (Main program: _ParSNP_)

Note: Some of the parameters described below is not used for all analysis types.
* **params.reads**: This is where the path to the reads used in the `Reads` analysis type described above is supplied. The suffix of the reads need to be supplied, e.g. `*.fastq.gz`.
* **params.assemblies**: This is where the path to the assemblies used in the `Core` and `Assembly` analysis types are supplied. The suffix of the files need to be supplied, e.g. `*fasta`.

### General
* **params.deduplicate**: Should duplicate samples be removed? Default: `true`. Sequences that are 100% similar in the alignment will be removed and listed in an output file if this is set to `true`. This will make the analyses run slightly faster.
* **params.filter_snps**: Should SNPs be filtered, so that only parsimony informative sites remain? Default: `true`. The program snp-sites will filter the alignment, removing constant sites, and supply IQTree with the number of constant A, T, C and G. This will significantly reduce the analysis time for IQTree, as a longer alignment will take much longer to analyse. It is therefore recommended to keep this option set to `true`.

### Program-related settings
* **params.refdb**: This is the path to the sketched mash database used by Panaroo-QC. 
* **params.clean_mode**: This option refers to the Panaroo-option `clean_mode`. More information [here](https://gtonkinhill.github.io/panaroo/#/gettingstarted/params).
* **params.prokka_additional**: This parameter specifies any additional options passed to Prokka, typically `--proteins`. The options must be written as they would be in a manual run of Prokka. Thus, if using `--proteins`, you must supply both the option and the path to the reference used.
* **params.snippyref**: The full path to the fasta file reference used by Snippy.
* **params.R1**: The file ending of the R1 read files, e.g. `*1.fastq.gz` or `*R1.fastq.gz`
* **params.R2**: The file ending of the R2 read files, e.g. `*2.fastq.gz` or `*R2.fastq.gz`
* **params.suffix**: This parameter denotes what must be removed from the R1 file name to obtain the sample ID that is shared between the two files, e.g. `_R1.fastq.gz` or `_1.fastq.gz`. Thus, everything before the string specified here should be shared between the two read files.
* **params.parsnp_ref**: This parameter specifies which assembly ParSNP use as a reference in the analysis. Default value is "!", i.e. a random assembly from the input data. Note that if you specify a specific genome within the sample input, it will appear as a duplicate in the analysis. Usually specified as the longest genome among the input samples.
* **params.treebuilder**: This parameter specifies which treebuilder Gubbins will use, either `raxml`, `fasttree`, or `hybrid`. The `raxml` option is default, but may increase analysis time slightly.
* **params.gubbinsmodel**: This parameter specifies which evolutionary model Gubbins will use. Default: `GTRGAMMA`.
* **params.iqtree_model**: This parameter specifies which evolutionary model IQTree will use, default: `GTR+I+F`. For optimal model detection, use `MFP`.
* **params.bootstrap**: This parameter specifies the number of ultrafast bootstrap replicates, default: `1000`.
* **params.outgroup**: This parameter supplies the outgroup that IQTree will use to root the tree, default: ` `.


