# Compliance check
CERN as SCOAP3 host organization and signatory of contracts with publishers is responsible for making sure that the content delivered by publishers is correct according to contracts. The compliance check verifies that all received articles are eligible for payment by checking arXiv categories, publication dates, licenses, files attached and appropriate markings in these files. 

If either one of the following checks is not fulfilled, then the article will be considered as not compliant and will be eligible for payment penalties.

## Checks
### Arxiv number
For each article from the partially covered journal, the primary arXiv category has to be one of the following: `hep-ex, hep-lat, hep-ph, hep-th`.

### Files
For each article there has to be an `xml` file with metadata information. Also there has to be a `PDF` and/or a `PDF/A` fulltext file.

### Publication date
Each article has to be available for our automatic harvester no later than **24 hours** after its publication (DOI registration). We validate the date of publication through the [Crossref API](https://www.crossref.org/).

### Founded by
Each article has to include in it's text the `Founded by SCOAP3` marking.

### Author rights
Each article **can** include copyright information, but the copyright cannot belong to an institution or publisher to conform with the Creative Common license. It is acceptable if an article does not contain any copyright information.

### Licence
The articles must be licensed under Creative Commons Attribution License and has to include corresponding marking. (e.g. `Open Access under CC BY license`)