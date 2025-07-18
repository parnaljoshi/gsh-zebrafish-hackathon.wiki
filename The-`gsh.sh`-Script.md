The `gsh.sh` file is a Bash script that runs a genomic analysis pipeline to identify "Genomic Safe Harbors" — regions of the genome that are safe for inserting transgenes without interfering with important genomic functions. This workflow has been adapted from https://github.com/erikaznauryan/GSH-1, and the criteria for identifying safe harbor sites are based on the work by [Aznauryan et al., 2022](https://doi.org/10.1016/j.crmeth.2021.100154)

### Key Steps Inside `gsh.sh`:

- **Argument Parsing**: Takes various inputs to decide which genomic elements to exclude (e.g., genes, oncogenes, enhancers, etc.) and how far safe harbors should be from them.
- **Data Processing**:
  - Extracts regions like genes, oncogenes, etc. from GTF/BED files.
  - Converts GTF to BED format.
  - Adds buffer distances ("flanks") around each region.
  - Sorts and merges overlapping intervals.
- **Safe Harbor Identification**:
  - Subtracts merged "unsafe" regions from the entire genome.
  - Outputs the remaining regions as "Safe Harbors."
  - Extracts FASTA sequences of those regions.
- **Output**:
  - All intermediate and final outputs are saved in `tmpGsh/`, `Safe_harbors.bed`, and `Safe_harbors.fasta`.
  - Final output is copied into the `/output` folder for visibility outside the Docker container.