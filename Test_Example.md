# Run test examples

A full breakdown of how to run the workflow using the example dataset in `tests/`.



## 1. Install workflow

Pull workflow from GitHub.
```bash
git clone https://github.com/TimothyStephens/Coverage_Quant.git
cd Coverage_Quant
```

Setup conda environment
```bash
conda env create -f environment.yaml
conda activate Coverage_Quant
```



## 1. Coverage_Quant.py Snakemake Workflow

Now that the workflow has been installed we can run the test config and sample files privided on the GitHub repository.
These run files are for analysis of samples from Timothy G Stephens, XXXXXXXXXXXXX (To Be Published)
```bash
# Combine and uncompress the reference data.
zcat tests/data/combined_MAGs.1.fa.gz tests/data/combined_MAGs.2.fa.gz > tests/data/combined_MAGs.fa
```

Run expression quantification analyses workflow. This command will download, trim, combine, and quantify the samples listed in the `samples.tsv` file that we just downloaded.
```bash
./Coverage_Quant.py --module coverage --configfile tests/config/config.yaml
```

Once the workflow has finished running it will produce a report file (`results/YNP/report.zip`) that can be unzipped and viewed in a browser to check the performance of each sample through the workflow.
The final coverage results will be in `results/YNP/mapping/Combined`
Users can either chose to analyze the `coverage.tsv.gz` files using their own downstream analysis scripts OR use the provided analysis scripts (see below).



## 2. Coverage analysis

If you are starting at this stage, download the test files.
```bash
cd scripts/
cp ../tests/data/mag_metadata.tsv ../tests/data/YNP_onlyMAGs_* .
```
The `samples.tsv`, `coverage.tsv.gz`, and `coverage.read_stats.tsv` files can be substituted for those produced/used by the previous step if desired.
```bash
cp ../results/YNP/mapping/Combined/coverage.tsv.gz ../results/YNP/mapping/Combined/coverage.read_stats.tsv ../config/samples.tsv .
```



### Analysis

Five analysis and plotting scripts are provided for use with the results from the snakemake workflow.
The scripts are designed to run with minimal adjustment, baring the parts labeled in <span style="color:red">RED</span> when required.

- `Alpha_diversity.Rmd`: Calculate alpha-diversity scores.
- `Beta_diversity.Rmd`: Calculate beta-diversity scores.
- `Coverage_barplot.Rmd`: Bar plot of coverage results (total reads, TPM, and RPKM).
- `Coverage_Network.Rmd`: Perform network analysis using coabundance.
- `Coverage_heatmap.Network_Selected_SubSets.Rmd`: Plot Heatmap of specific MAGs selected from network (or any other means).
NOTE: For each Rmarkdown script, there will be an example knitted HTML file in `tests/example_htmls/`.


