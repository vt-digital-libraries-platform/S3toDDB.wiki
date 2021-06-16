# Special cases for CSV values

## _**Visibility**_ field: 
* For collection metadata file, if _**Visibility**_ field is not provided, it is set to FALSE.
* For item metadata file, if _**Visibility**_ field is not provided, it is set to TRUE.

## IAWA repository
### _**Rights**_ and _**Bibliographic Citation**_ fields 
* If they are not provided in the metadata file, the rights_statement and bibliographic_citation will be auto-generated based on the title field

### **_Circa_** field
* We are not using Circa field any more, metadata file should be updated to combine Circa field, start_date and end_date fields into one display_date field

## SWVA repository
### _**Parent Collection**_ field
* This field is provided in collection metadata file to indicate collection and sub-collection parent-child relationships.

### **_Thumbnail Path_** field
* This field is provided in collection metadata file to indicate the path to the representative image for the sub_collection.

## Hokies@home repository
### _**Parent Collection**_ field
* This field is provided in the archive metadata file to indicate collection and item parent-child relationships.

### _**Filename**_ field
* This field is provided in the archive metadata file to infer the values for thumbnail_path and manifest_url.