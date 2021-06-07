# Key names for Amazon S3 object uploading

* The files for uploading can be accessible at https://img.cloud.lib.vt.edu/[repo_name]/[collection_identifier]/.
* Only the following 3 key names (CSV file names) are acceptable objects to be uploaded to the S3 bucket

## index.csv
* The index.csv file are generated using https://github.com/VTUL/iiif_s3_tools. It provides parent-child relationships among collections and items. It also provides paths to individual metadata CSV files for items in sub-collections.

## collection_metadata.csv 
* The collection_metadata.csv file is provides by each of stakeholders of the corresponding repositories. It contains metadata for all the collections in the repository.

## archive_metadata.csv 
* The archive_metadata.csv file is provides by each of stakeholders of the corresponding repositories. It contains metadata for all the items in the repository.
