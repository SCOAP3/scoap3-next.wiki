# Using the API
SCOAP3 API allows search and harvest of all articles metadata and its fulltext files. The limitation is that maximum number of articles metadata downloaded per request is 10; this can be changed when using the **unlimited API** as a [registered partner](https://github.com/SCOAP3/scoap3-next/wiki/For-partners). All data are exported in JSON format.

## Basic request
Base URL for SCOAP3 API is: [https://backend.scoap3.org/api/search/article/?format=json](https://backend.scoap3.org/api/search/article/?format=json). To perform an easy search one can use the `search` parameter to specify a single search pattern.
**Example URL:** [https://backend.scoap3.org/api/search/article/?format=json&search=higgs](https://backend.scoap3.org/api/search/article/?format=json&search=higgs)

## Request parameters
<table>
 <thead>
  <tr>
    <th>Parameter</th>
    <th>Description</th> 
  </tr>
 </thead>
 <tbody>
  <tr>
    <td><b>search</b></td>
    <td>pattern</td>
  </tr>
  <tr>
    <td><b>size</b></td>
    <td>number of returned results (max 10 for not authorized queries)</td>
  </tr>
  <tr>
    <td><b>page</b></td>
    <td>number of page in results</td>
  </tr>
</tbody>
</table>

## Search pattern parameters
The `search` parameter contains a query search pattern. Pattern can be a **single search term**, contain a **logical operator AND, OR**, use any of metadata JSON fields or use additional filters.

**Examples of search patterns:**
* [higgs](https://backend.scoap3.org/api/search/article/?format=json&search=higgs)
* [ATLAS OR CMS](https://backend.scoap3.org/api/search/article/?format=json&search=ATLAS%20OR%20CMS)
* [authors.surname:Stoica](https://backend.scoap3.org/api/search/article/?format=json&search=authors.surname:Stoica)
* [dois:"10.1155/2018/4130417"](https://backend.scoap3.org/api/search/article/?format=json&search:%2210.1155%2F2018%2F4130417%22)

## Example result
<pre>
{
  "aggregations": {
    "collaboration": {
      "buckets": [],
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0
    },
    "country": {
      "buckets": [
        {
          "doc_count": 1,
          "key": "Romania"
        }
      ],
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0
    },
    "journal": {
      "buckets": [
        {
          "doc_count": 1,
          "key": "Advances in High Energy Physics"
        }
      ],
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0
    },
    "record_creation_date": {
      "buckets": [
        {
          "doc_count": 1,
          "key": 1514764800000,
          "key_as_string": "2018"
        }
      ]
    }
  },
  "hits": {
    "hits": [
      {
        "created": "2018-10-10T07:30:29.061397+00:00",
        "id": 43025,
        "links": {
          "self": "https://repo.scoap3.org/api/records/43025"
        },
        "metadata": {
          "$schema": "http://repo.scoap3.org/schemas/hep.json",
          "_files": [
            {
              "bucket": "0369e325-67fc-4abe-bde3-d0d6c7387836",
              "checksum": "md5:8c329dea8584d00c850e6080d4ff2958",
              "filetype": "pdf",
              "key": "10.1155/2018/4130417.pdf",
              "size": 2440291,
              "version_id": "caa12ff5-f549-49bf-a513-59df58ddaf71"
            },
            {
              "bucket": "0369e325-67fc-4abe-bde3-d0d6c7387836",
              "checksum": "md5:e88bf45da1b35b3f6d19033fd5cf0174",
              "filetype": "xml",
              "key": "10.1155/2018/4130417.xml",
              "size": 199651,
              "version_id": "78ccf678-4af4-4262-8b19-f25cac66d23b"
            }
          ],
          "_oai": {
            "id": "oai:repo.scoap3.org:43025",
            "sets": [
              "AHEP"
            ],
            "updated": "2019-05-10T13:40:14Z"
          },
          "abstracts": [
            {
              "source": "Hindawi",
              "value": "The black hole information paradox and the black hole entropy are currently extensively researched. The consensus about the solution of the information paradox is not yet reached, and it is not yet clear what can we learn about quantum gravity from these and the related research. It seems that the apparently irreducible paradoxes force us to give up on at least one well-established principle or another. Since we are talking about a choice between the principle of equivalence from general relativity and some essential principles from quantum theory, both being the most reliable theories we have, it is recommended to proceed with caution and search more conservative solutions. These paradoxes are revisited here, as well as the black hole complementarity and the firewall proposals, with an emphasis on the less obvious assumptions. Some arguments from the literature are reviewed, and new counterarguments are presented. Some less considered less radical possibilities are discussed, and a conservative solution, which is more consistent with both the principle of equivalence from general relativity and the unitarity from quantum theory, is discussed."
            }
          ],
          "acquisition_source": {
            "date": "2019-05-10T15:34:49.573960",
            "method": "Hindawi",
            "source": "Hindawi",
            "submission_number": "5e780fa2732811e99fff02163e01809a"
          },
          "arxiv_eprints": [
            {
              "categories": [
                "gr-qc",
                "hep-th",
                "83C57, 83C05, 83C15, 83C75, 81T20"
              ],
              "value": "1807.05864v1"
            }
          ],
          "authors": [
            {
              "affiliations": [
                {
                  "country": "Romania",
                  "value": "Department of Theoretical Physics, National Institute of Physics and Nuclear Engineering – Horia Hulubei, Bucharest, Romania"
                }
              ],
              "full_name": "Stoica, Ovidiu Cristinel",
              "given_names": "Ovidiu Cristinel",
              "orcid": "0000-0002-2765-1562",
              "raw_name": "Stoica, Ovidiu Cristinel",
              "surname": "Stoica"
            }
          ],
          "collections": [
            {
              "primary": "Advances in High Energy Physics"
            }
          ],
          "control_number": "43025",
          "copyright": [
            {
              "holder": "",
              "material": "",
              "statement": "Copyright © 2018 Ovidiu Cristinel Stoica.",
              "year": "2018"
            }
          ],
          "dois": [
            {
              "value": "10.1155/2018/4130417"
            }
          ],
          "imprints": [
            {
              "date": "2018-10-10",
              "publisher": "Hindawi"
            }
          ],
          "license": [
            {
              "license": "CC-BY-3.0",
              "url": "http://creativecommons.org/licenses/by/3.0/"
            }
          ],
          "page_nr": [
            16
          ],
          "publication_info": [
            {
              "artid": "",
              "journal_issue": "",
              "journal_title": "Advances in High Energy Physics",
              "journal_volume": "",
              "material": "",
              "page_end": "",
              "page_start": "4130417",
              "pubinfo_freetext": "",
              "year": 2018
            }
          ],
          "record_creation_date": "2018-10-10T09:30:28.748623",
          "record_creation_year": 2018,
          "titles": [
            {
              "source": "Hindawi",
              "subtitle": "",
              "title": "Revisiting the Black Hole Entropy and the Information Paradox"
            }
          ]
        },
        "updated": "2019-05-10T13:40:14.540094+00:00"
      }
    ],
    "total": 1
  },
  "links": {
    "self": "https://repo.scoap3.org/api/records/?sort=-record_creation_date&q=doi%3A%2210.1155%2F2018%2F4130417%22&page=1&size=10"
  }
}
</pre>

# Metadata
## Example record
Bellow the metadata of [record 43025](https://repo.scoap3.org/records/43025) can be seen.

<pre>
{
  "$schema": "http://repo.scoap3.org/schemas/hep.json",
  "_files": [
    {
      "bucket": "0369e325-67fc-4abe-bde3-d0d6c7387836",
      "checksum": "md5:8c329dea8584d00c850e6080d4ff2958",
      "filetype": "pdf",
      "key": "10.1155/2018/4130417.pdf",
      "size": 2440291,
      "version_id": "caa12ff5-f549-49bf-a513-59df58ddaf71"
    },
    {
      "bucket": "0369e325-67fc-4abe-bde3-d0d6c7387836",
      "checksum": "md5:e88bf45da1b35b3f6d19033fd5cf0174",
      "filetype": "xml",
      "key": "10.1155/2018/4130417.xml",
      "size": 199651,
      "version_id": "78ccf678-4af4-4262-8b19-f25cac66d23b"
    }
  ],
  "_oai": {
    "id": "oai:repo.scoap3.org:43025",
    "sets": [
      "AHEP"
    ],
    "updated": "2019-05-10T13:40:14Z"
  },
  "abstracts": [
    {
      "source": "Hindawi",
      "value": "The black hole information paradox and the black hole entropy are currently extensively researched. The consensus about the solution of the information paradox is not yet reached, and it is not yet clear what can we learn about quantum gravity from these and the related research. It seems that the apparently irreducible paradoxes force us to give up on at least one well-established principle or another. Since we are talking about a choice between the principle of equivalence from general relativity and some essential principles from quantum theory, both being the most reliable theories we have, it is recommended to proceed with caution and search more conservative solutions. These paradoxes are revisited here, as well as the black hole complementarity and the firewall proposals, with an emphasis on the less obvious assumptions. Some arguments from the literature are reviewed, and new counterarguments are presented. Some less considered less radical possibilities are discussed, and a conservative solution, which is more consistent with both the principle of equivalence from general relativity and the unitarity from quantum theory, is discussed."
    }
  ],
  "acquisition_source": {
    "date": "2019-05-10T15:34:49.573960",
    "method": "Hindawi",
    "source": "Hindawi",
    "submission_number": "5e780fa2732811e99fff02163e01809a"
  },
  "arxiv_eprints": [
    {
      "categories": [
        "gr-qc",
        "hep-th",
        "83C57, 83C05, 83C15, 83C75, 81T20"
      ],
      "value": "1807.05864v1"
    }
  ],
  "authors": [
    {
      "affiliations": [
        {
          "country": "Romania",
          "value": "Department of Theoretical Physics, National Institute of Physics and Nuclear Engineering \u2013 Horia Hulubei, Bucharest, Romania"
        }
      ],
      "full_name": "Stoica, Ovidiu Cristinel",
      "given_names": "Ovidiu Cristinel",
      "orcid": "0000-0002-2765-1562",
      "raw_name": "Stoica, Ovidiu Cristinel",
      "surname": "Stoica"
    }
  ],
  "collections": [
    {
      "primary": "Advances in High Energy Physics"
    }
  ],
  "control_number": "43025",
  "copyright": [
    {
      "holder": "",
      "material": "",
      "statement": "Copyright \xa9 2018 Ovidiu Cristinel Stoica.",
      "year": "2018"
    }
  ],
  "dois": [
    {
      "value": "10.1155/2018/4130417"
    }
  ],
  "imprints": [
    {
      "date": "2018-10-10",
      "publisher": "Hindawi"
    }
  ],
  "license": [
    {
      "license": "CC-BY-3.0",
      "url": "http://creativecommons.org/licenses/by/3.0/"
    }
  ],
  "page_nr": [
    16
  ],
  "publication_info": [
    {
      "artid": "",
      "journal_issue": "",
      "journal_title": "Advances in High Energy Physics",
      "journal_volume": "",
      "material": "",
      "page_end": "",
      "page_start": "4130417",
      "pubinfo_freetext": "",
      "year": 2018
    }
  ],
  "record_creation_date": "2018-10-10T09:30:28.748623",
  "record_creation_year": 2018,
  "titles": [
    {
      "source": "Hindawi",
      "subtitle": "",
      "title": "Revisiting the Black Hole Entropy and the Information Paradox"
    }
  ]
}
</pre>

## JSON Schema
The schema describing the metadata used to export data from the repository is available here: [http://repo.scoap3.org/schemas/hep.json](http://repo.scoap3.org/schemas/hep.json).

## JSON tag description
Most of the JSON fields are self explanatory but the summary can be found below.
<table>
 <thead>
  <tr>
    <th>Field</th>
    <th>Description</th> 
  </tr>
 </thead>
 <tbody>
  <tr>
    <td><b>abstract</b></td>
    <td>list of abstracts of an article<br>
    <i>source</i> - source of the abstract<br>
    <i>value</i> - content of the abstract</td>
  </tr>
<tr>
    <td><b>acquisition_source</b></td>
    <td>information about article origin and delivery<br>
    <i>date</i> - date of acquisition delivered by publisher<br>
    <i>method</i> - name of harvester<br>
<i>source</i> - source of the article<br>
<i>submission_number</i> - unique ID of harvest</td>
  </tr>
<tr>
    <td><b>arxiv_eprints</b> (optional)</td>
    <td>
        list of arXiv IDs<br/>
        <i>value</i> - arXiv ID<br/>
        <i>categories</i> - arXiv categories. First element is always the primary category, followed by the secondary categories (if any).<br/>
    </td>
  </tr>
<tr>
    <td><b>authors</b></td>
    <td>information about articles authors<br>
    <i>full-name</i> - full name of the author<br>
<i>given-names</i> - given names of the author<br>
<i>orcid</i> (optional) - ORCID number<br>
<i>raw-name</i> (optional) - authors name as in the metadata<br>
<i>surname</i> - authors surname<br>
</td>
  </tr>
<tr>
    <td><b>authors.affiliations</b></td>
    <td>list of authors affiliations<br>
    <i>country</i> - extracted country of affiliation<br>
<i>value</i> - affiliation name as in the metadata<br>
</td>
  </tr>
<td><b>collaborations</b> (optional)</td>
    <td>
        <i>value</i> - Collaboration name as it appears on the paper
    </td>
</tr>
<tr>
    <td><b>control_number</b></td>
    <td>unique ID of the article in SCOAP3 repository (former recid)</td>
</tr>
<tr>
    <td><b>copyright</b></td>
    <td>article copyright information<br>
    <i>holder</i> - holder of copyright<br>
<i>material</i><br>
<i>statement</i> - statement as in the metadata<br>
<i>year</i> - year of the copyright<br>
</td>
  </tr>
<tr>
    <td><b>dois</b></td>
    <td>list of DOIs assigned to this article</td>
</tr>
<tr>
<td><b>imprints</b></td>
    <td>publication information<br>
    <i>date</i> - publication date<br>
    <i>publisher</i> - name of publisher<br>
</td>
</tr>
<tr>
<td><b>license</b></td>
    <td>articles license information<br>
    <i>license</i> - type of license<br>
<i>url</i> - link to full license information<br>
</td>
</tr>
<tr>
<td><b>page_nr</b> (optional)</td>
    <td>number of pages</td>
</tr>
<tr>
<td><b>publication_info</b></td>
    <td>bibliographic information about article<br>
<i>material</i> (optional) - type of the paper: article, corrigendum, addendum, erratum<br>
<i>artid</i> (optional) - publishers article ID<br>
<i>journal_issue</i> (optional) - issue of journal<br>
<i>journal_title</i> - title of journal<br>
<i>journal_volume</i> (optional) - volume of journal<br>
<i>note</i> (optional) - publication notes<br>
<i>page_end</i> (optional) - ending page of article<br>
<i>page_start</i> (optional) - starting page of article<br>
<i>pubinfo_freetext</i> (optional) - publication infomrmation<br>
<i>year</i> - publication year<br>
</td>
</tr>
<tr>
<td><b>record_creation_date</b></td>
    <td>creation date of the record in the repository</td>
</tr>
<tr>
<td><b>titles</b></td>
    <td>list of titles available for the article<br>
<i>source</i> - source of the title<br>
<i>subtitle</i><br>
<i>title</i><br>
</td>
</tr>
<td><b>_files</b></td>
    <td>fulltext files attached to the record<br>
<i>bucket</i> - virtual location of file<br>
<i>checksum</i><br>
<i>filetype</i><br>
<i>key</i> - file name<br>
<i>size</i> - file size in bytes<br>
<i>version_id</i> - internal identifier for file version<br>
</td>
</tr>
 </tbody>
</table>

## Control returned fields
It is possible to get only a subset of available fields using the `_source` parameter. All above mentioned fields and subfields can be used. Multiple fields have to be separated by a comma (`,`).

Examples:
* [https://repo.scoap3.org/api/records?_source=control_number](https://repo.scoap3.org/api/records?_source=control_number): to query only the control numbers
* [https://repo.scoap3.org/api/records?_source=control_number,authors.affiliations.country](https://repo.scoap3.org/api/records?_source=control_number,authors.affiliations.country): to query control numbers and the countries the author is affiliated, using the `affiliations` and `country` subfields.

# Downloading files
Files can be downloaded one-by-one only. Links to files can be constructed in the following way: `https://repo.scoap3.org/api/files/` + `bucket` + `/` + `key`

Links (for the same record as in the example) will look like this:
* [https://repo.scoap3.org/api/files/0369e325-67fc-4abe-bde3-d0d6c7387836/10.1155/2018/4130417.pdf](https://repo.scoap3.org/api/files/0369e325-67fc-4abe-bde3-d0d6c7387836/10.1155/2018/4130417.pdf)
* [https://repo.scoap3.org/api/files/0369e325-67fc-4abe-bde3-d0d6c7387836/10.1155/2018/4130417.xml](https://repo.scoap3.org/api/files/0369e325-67fc-4abe-bde3-d0d6c7387836/10.1155/2018/4130417.xml)
