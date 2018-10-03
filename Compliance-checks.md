# Compliance check steps
The compliance check verifies that all received articles have the required files and markings in its text. If either one of the following checks is not fulfilled, then the article will be considered as not compliant.

## Checks
### Arxiv number
For each article the primary arxiv category has to be one of the following: hep-ex, hep-lat, hep-ph, hep-th.

### Files
For each article there has to be an `xml` file with metadata information. Also there has to be a `pdf` and/or a `pdfa` document containing the article.

### Publication date
Each article has to be available for our automatic harvester no later then 24 hours after its publication. We validate the date of publication through the [Crossref API](https://www.crossref.org/).

### Founded by
Each article has to include in its text the `Founded by SCOAP3` marking.

### Author rights
Each article **can** include copyright information, but the copyright cannot belong to an institution or publisher to conform with the Creative Common license. It is acceptable if an article does not contain any copyright information.

### Licence
The articles must be licensed under Creative Commons Attribution and has to include corresponding marking. (e.g. `Open Access under CC BY license`)