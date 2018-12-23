Welcome to the mutation-signature-explorer-docker wiki!

This wiki contains information about running iMuSE locally.

A good place to start is on the [Concepts](./Concepts) page.

When running iMuSE locally, you will be able to customize:
- signatures, via the [iMuSE Signatures Metadata File](./Metadata-File-Format:-Signatures)
- mutation data, via the [iMuSE Mutation Data Metadata File](./Metadata-File-Format:-Mutation-Data)

The above two metadata files tell iMuSE where to look in the `obj` directory for files. The wiki pages starting with "File Format:" in the sidebar to the right specify the file formats to which the above metadata files point.

#### The `obj` directory
This is the directory on your computer that will be mounted to the docker container. 