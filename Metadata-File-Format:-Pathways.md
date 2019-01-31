The Pathways metadata file specifies where files with lists of genes for each pathway can be found.
This file should be located in the `obj` directory and named `meta-pathways.tsv`.


The following columns are required:
- `Pathways Group`: A name for the group of pathways included in the referenced pathways file.
- `Path to Pathways File`: Path to the [pathways file](https://github.com/lrgr/imuse-docker/wiki/File-Format:-Pathways). Relative to the `obj` directory.
- `Publication`: A citation for this data.

An example of this file is as follows

| Pathways Group | Path to Pathways File | Publication |
|----------------|-----------------------|-------------|
| DNA Damage Repair | `pathways/Knijnenburg2018/processed/pathways.Knijnenburg2018-DDR.tsv` | Knijnenburg et al., Cell Reports 2018 |
| ... | ... | ... |