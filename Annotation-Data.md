The dataset used is a collection of publicly available genome annotation files for **Danio rerio (zebrafish)** assembly **GRCz11**, which includes:

| File Name                                    | Description                                | Format   |
| -------------------------------------------- | ------------------------------------------ | ---------|
| `Danio_rerio.GRCz11.113.gtf`                 | Protein coding gene annotations            | `.gtf`   |           
| `Danio_rerio.GRCz11.dna.primary_assembly.fa` | Zebrafish GRCz11 genome assembly           | `.fasta` |
| `danRer11-centromeres.tsv`                   | Centromere coordinates                     | `.tsv`   |
| `danRer11-chromInfo.txt`                     | Lengths of all chromosomes                 | `.txt`   |
| `danRer11-chrom_coordinates.bed`             | Coordinates of all chromosomes             | `.bed`   |
| `danRer11-enhancers.bed`                     | Enhancer element annotations               | `.bed`   |
| `danRer11-gaps.txt`                          | Gaps in the genome assembly                | `.txt`   |
| `danRer11-lncRNA.gtf`                        | long non-coding RNA gene annotations       | `.gtf`   |
| `danRer11-miRNAs.bed`                        | microRNA annotations                       | `.bed`   |
| `danRer11-oncogenes_list.txt`                | Potential oncogenes list                   | `.txt`   |
| `danRer11-tRNAs.gtf`                         | tRNA gene annotations                      | `.gtf`   |

All of these are placed in a folder called `AnnotationData/`, which is used as a shared volume inside Docker.