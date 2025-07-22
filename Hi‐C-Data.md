### Dataset

The Hi-C dataset provided is obtained from [4D Nucleome Data Portal](https://data.4dnucleome.org/Cairns_zf_embryo_HiC) based on the work by [Wike et al., 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8168589/). The four files uploaded under the Box subfolder `Hi-C` are processed files that indicate A/B compartments for the 4 developmental stages, namely:
1. 128-cell (2.25 hpf)
2. Sphere (4 hpf)
3. 50% epiboly (5.3 hpf)
4. Prim-5 (24 hpf)

The A/B compartments have been detected using HiCExplorer (V2.1.4, https://hicexplorer.readthedocs.io/en/latest/content/News.html#release-2-1-4) with hicPCA on 100kb normalized and corrected matrices for each timepoint to create the BigWig of the first and second principal component analysis [Wike et al., 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8168589/). 

To learn more about the developmental timpoints in zebrafish, follow this link https://zfin.org/zf_info/zfbook/stages/

The raw data, and other processed datasets are available at [4D Nucleome Data Portal](https://data.4dnucleome.org/Cairns_zf_embryo_HiC).

### Resources to get started

1. https://genome.ucsc.edu/goldenPath/help/bigWig.html
2. https://bioconductor.org/books/devel/OHCA/pages/principles.html
3. https://github.com/aidenlab/welcome
4. https://pmc.ncbi.nlm.nih.gov/articles/PMC4347522/
5. https://pubmed.ncbi.nlm.nih.gov/30218370/

### Reading a `.bw` file:

Converting a `.bw` file requires the `bigWigToWig` tool, which can be downloaded from [UCSC](https://hgdownload.soe.ucsc.edu/admin/exe/). This tool can be used as:

```bash
bigWigToWig in.bw out.wig
```