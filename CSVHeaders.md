# Original Headers (Order does not matter)

See [master Branch](https://github.com/vt-digital-libraries-platform/S3toDDB/blob/master/lambda_function.py)


* Identifier: It is a required field. It should be unique among all collections and items. 
* Title: It is a required field
* Description, Rights, Bibliographic Citation, Rights Holder, Extent: They are single-valued fields
* Creator, Source, Subject, Coverage, Language, Type, Is Part Of, Medium, Format, Related URL, Contributor, Tags, Provenance, Identifier2, Reference: They are multi-valued fields 

# DC term Headers

See [dcheader Branch](https://github.com/vt-digital-libraries-platform/S3toDDB/blob/dcheader/lambda_function.py)

* dcterms.identifier: It is a required field. It should be unique among all collections and items. 
* dcterms.title: It is a required field
* dcterms.description, dcterms.bibliographicCitation, dcterms.extent, dcterms.rights, dcterms.rightsHolder: They are single-valued fields
* dcterms.creator, dcterms.contributor, dcterms.coverage, dcterms.format, dcterms.isPartOf,
  dcterms.language, dcterms.medium, dcterms.provenance, dcterms.references, dcterms.relation,
  dcterms.source, dcterms.subject, dcterms.type, Identifier2: They are multi-valued fields

