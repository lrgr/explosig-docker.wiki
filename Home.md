Welcome to the mutation-signature-explorer-docker wiki!

This wiki contains information about running iMuSE locally.

A good place to start is on the [Concepts](./Concepts) page.

When running iMuSE locally, you will be able to customize:
- **signatures**, via the [iMuSE Signatures Metadata File](./Metadata-File-Format:-Signatures)
- **mutation data**, via the [iMuSE Mutation Data Metadata File](./Metadata-File-Format:-Mutation-Data)
- **clinical variables**, via the [iMuSE Clinical Variables Metadata File](./Metadata-File-Format:-Clinical-Variables)
- **pathways**, via the [iMuSE Pathways Metadata File](./Metadata-File-Format:-Pathways)
- **featured configurations**, via the [iMuSE Featured Metadata File](./Metadata-File-Format:-Featured)
- **trinucleotide counts**, via the [iMuSE Trinucleotide Counts Metadata File](./Metadata-File-Format:-Trinucleotide-Counts)

The above metadata files tell iMuSE where to look in the `obj` directory for files. The wiki pages starting with "File Format:" in the sidebar to the right specify the file formats to which the above metadata files point.

Any files that are specified in the metadata files but that are not found by iMuSE are assumed to be hosted in the UMIACS object store, and will be downloaded when the iMuSE server docker container starts by automatically running [this script](https://github.com/lrgr/mutation-signature-explorer-server/blob/master/app/prestart.sh). So any custom data files that are specified in the metadata files must already exist in the local `obj` directory when the container starts or else the script will erroneously attempt to download it from UMIACS and fail.

It may be helpful to know that most of the file formats for metadata files and other files used by iMuSE adopt a [_narrow_](https://en.wikipedia.org/wiki/Wide_and_narrow_data) format (also known as _long_, _tidy_, or _molten_).
