The featured configurations metadata file contains optional export codes corresponding to "featured" reproductions of figures from mutation signature publications. If the file is empty then the table of featured configurations will not appear on the iMuSE home page.

It must be located at `obj/meta-featured.tsv`

This file contains the following columns:

- `iMuSE Export Code`: The code in the export URL (the part of the URL following the dash)
- `Name`: The name of the configuration
- `Description`: A description of the configuration.
- `Publication`: A citation.

An example of this file is as follows:

| iMuSE Export Code | Name | Description | Publication |
|-----|-----|-----|-----|
| a7941f1z | Figures 4 and 3a | A really great result | Keller et al., bioRxiv 2032 |
| 650aadfx | Figures 1a, 1b, and 1d | A failed experiment | Keller et al., Nature 1801 |
| ... | ... | ... | ... |