The SCOAP3 repository supports OAI-PMH feeds following the official OAI-PMH protocol. The SCOAP3 repository handler is publicly available at: [https://beta.scoap3.org/oai2d](https://beta.scoap3.org/oai2d).

Detailed information about the available sets can be found at [http://beta.scoap3.org/oai2d?verb=Identify](http://beta.scoap3.org/oai2d?verb=Identify).

Currently only MARCXML metadata format is supported. For further information visit [http://beta.scoap3.org/oai2d?verb=ListMetadataFormats](http://beta.scoap3.org/oai2d?verb=ListMetadataFormats)

The details of the MARCXML export are the following.
* The encoding is UTF8.
* Subfield values are texts.
* MathML and LaTeX are supported in the title and abstract.
* A FFT tag is used to provide the URLs of available PDF and XML full-text files.
* MARCXML tags description available in the documentation below.

Example queries:
* Query all records in the PRD set from 2019-02-28: [https://beta.scoap3.org/oai2d?set=PRD&verb=ListRecords&from=2019-02-28T00%3A00%3A00&metadataPrefix=marc21](https://beta.scoap3.org/oai2d?set=PRD&verb=ListRecords&from=2019-02-28T00%3A00%3A00&metadataPrefix=marc21)
* Query a specific record: [https://beta.scoap3.org/oai2d?verb=GetRecord&metadataPrefix=marc21&identifier=oai:beta.scoap3.org:31521](https://beta.scoap3.org/oai2d?verb=GetRecord&metadataPrefix=marc21&identifier=oai:beta.scoap3.org:31521)