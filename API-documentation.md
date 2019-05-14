# Using the API
SCOAP3 API allows search and harvest of all articles metadata and its fulltext files. The limitation is that maximum number of articles metadata downloaded per request is 10; this can be changed when using the **unlimited API** as a [registered partner](https://github.com/SCOAP3/scoap3-next/wiki/For-partners). All data are exported in JSON format
## Basic request
Base URL for SCOAP3 API is: `https://beta.scoap3.org/api/records`. To perform an easy search one can use the `q` parameter to specify a single search pattern.
**Example URL:** `https://beta.scoap3.org/api/records/?p=higgs`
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
    <td><b>q</b></td>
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
The `q` parameter contains a query search pattern. Pattern can be a **single search term**, contain a **logical operator AND, OR**, use any of metadata JSON fields or use additional filters.

**Examples of search patterns:**
* `higgs`
* `ATLAS OR CMS`
* `authors.surname:Stoica`, `dois:"10.1155/2018/4130417"`
* `authorscount:10` (not implemented yet)

The final query URL with url-encoding:<br>
`https://beta.scoap3.org/api/records/?q=dois%2210.1155%2F2018%2F4130417%22`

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
    "earliest_date": {
      "buckets": [
        {
          "doc_count": 1, 
          "key": 1514764800000, 
          "key_as_string": "2018"
        }
      ]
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
    }
  }, 
  "hits": {
    "hits": [
      {
        "created": "2018-10-10T07:30:29.061397+00:00", 
        "id": 43025, 
        "links": {
          "self": "https://beta.scoap3.org/api/records/43025"
        }, 
        "metadata": {
          "$schema": "http://beta.scoap3.org/schemas/hep.json", 
          "_collections": [
            "Advances in High Energy Physics", 
            "scoap3"
          ], 
          "_files": [
            {
              "bucket": "0369e325-67fc-4abe-bde3-d0d6c7387836", 
              "checksum": "md5:8c329dea8584d00c850e6080d4ff2958", 
              "filetype": "pdf", 
              "key": "10.1155/2018/4130417.pdf", 
              "size": 2440291, 
              "version_id": "8ae5a108-b5b9-4136-919e-d05887716aa2"
            }, 
            {
              "bucket": "0369e325-67fc-4abe-bde3-d0d6c7387836", 
              "checksum": "md5:e88bf45da1b35b3f6d19033fd5cf0174", 
              "filetype": "xml", 
              "key": "10.1155/2018/4130417.xml", 
              "size": 199651, 
              "version_id": "0c5dc70f-9c00-40cd-9dbc-5a29f7de6e96"
            }
          ], 
          "_oai": {
            "id": "oai:beta.scoap3.org:43025", 
            "sets": [
              "AHEP"
            ], 
            "updated": "2018-10-10T14:30:07Z"
          }, 
          "abstracts": [
            {
              "source": "Hindawi", 
              "value": "The black hole information paradox and the black hole entropy are currently extensively researched. The consensus about the solution of the information paradox is not yet reached, and it is not yet clear what can we learn about quantum gravity from these and the related research. It seems that the apparently irreducible paradoxes force us to give up on at least one well-established principle or another. Since we are talking about a choice between the principle of equivalence from general relativity and some essential principles from quantum theory, both being the most reliable theories we have, it is recommended to proceed with caution and search more conservative solutions. These paradoxes are revisited here, as well as the black hole complementarity and the firewall proposals, with an emphasis on the less obvious assumptions. Some arguments from the literature are reviewed, and new counterarguments are presented. Some less considered less radical possibilities are discussed, and a conservative solution, which is more consistent with both the principle of equivalence from general relativity and the unitarity from quantum theory, is discussed."
            }
          ], 
          "acquisition_source": {
            "date": "2018-10-10T16:30:07.208820", 
            "method": "Hindawi", 
            "source": "Hindawi", 
            "submission_number": "f8534740cc9811e8af9e02163e01809a"
          }, 
          "additional_files": [
            {
              "access": "INSPIRE-HIDDEN", 
              "description": "HINDAWI", 
              "type": "Fulltext", 
              "url": "http://downloads.hindawi.com/journals/ahep/2018/4130417.xml"
            }
          ], 
          "arxiv_eprints": [
            {
              "value": "arXiv:1807.05864v1"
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
              "statement": "Copyright \u00a9 2018 Ovidiu Cristinel Stoica.", 
              "year": "2018"
            }
          ], 
          "dois": [
            {
              "value": "10.1155/2018/4130417"
            }
          ], 
          "earliest_date": "2018-10-10", 
          "file_urls": [
            "http://downloads.hindawi.com/journals/ahep/2018/4130417.pdf", 
            "http://downloads.hindawi.com/journals/ahep/2018/4130417.a.pdf"
          ], 
          "files": [
            {
              "checksum": "8c329dea8584d00c850e6080d4ff2958", 
              "path": "full/0db88aed11daf6e003416ae1f02309557cabdd18.pdf", 
              "url": "http://downloads.hindawi.com/journals/ahep/2018/4130417.pdf"
            }, 
            {
              "checksum": "9e282dab0b4d4af817e829271916a1c2", 
              "path": "full/a006a6db54ff60dc63c07069c77100d28b3a1457.pdf", 
              "url": "http://downloads.hindawi.com/journals/ahep/2018/4130417.a.pdf"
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
            "16"
          ], 
          "publication_info": [
            {
              "artid": "", 
              "journal_issue": "", 
              "journal_title": "Advances in High Energy Physics", 
              "journal_volume": "", 
              "note": "", 
              "page_end": "", 
              "page_start": "4130417", 
              "pubinfo_freetext": "", 
              "year": 2018
            }
          ], 
          "record_creation_date": "2018-10-10T09:30:28.748623", 
          "titles": [
            {
              "source": "Hindawi", 
              "subtitle": "", 
              "title": "Revisiting the Black Hole Entropy and the Information Paradox"
            }
          ]
        }, 
        "updated": "2018-10-10T14:30:07.786120+00:00"
      }
    ], 
    "total": 1
  }, 
  "links": {
    "self": "https://beta.scoap3.org/api/records/?sort=record_creation_date&q=dois%2210.1155%2F2018%2F4130417%22&page=1&size=10"
  }
}
</pre>

# Metadata
## Example record
Bellow are the metadata of [record 43025](https://beta.scoap3.org/records/43025).
<pre>{u'$schema': u'http://beta.scoap3.org/schemas/hep.json',
 u'_collections': [u'Advances in High Energy Physics', u'scoap3'],
 u'_files': [{u'bucket': u'0369e325-67fc-4abe-bde3-d0d6c7387836',
              u'checksum': u'md5:8c329dea8584d00c850e6080d4ff2958',
              u'filetype': u'pdf',
              u'key': u'10.1155/2018/4130417.pdf',
              u'size': 2440291,
              u'version_id': u'8ae5a108-b5b9-4136-919e-d05887716aa2'},
             {u'bucket': u'0369e325-67fc-4abe-bde3-d0d6c7387836',
              u'checksum': u'md5:e88bf45da1b35b3f6d19033fd5cf0174',
              u'filetype': u'xml',
              u'key': u'10.1155/2018/4130417.xml',
              u'size': 199651,
              u'version_id': u'0c5dc70f-9c00-40cd-9dbc-5a29f7de6e96'}],
 u'_oai': {u'id': u'oai:beta.scoap3.org:43025',
           u'sets': [u'AHEP'],
           u'updated': u'2018-10-10T10:30:07Z'},
 u'abstracts': [{u'source': u'Hindawi',
                 u'value': u'The black hole information paradox and the black hole entropy are currently extensively researched. The consensus about the solution of the information paradox is not yet reached, and it is not yet clear what can we learn about quantum gravity from these and the related research. It seems that the apparently irreducible paradoxes force us to give up on at least one well-established principle or another. Since we are talking about a choice between the principle of equivalence from general relativity and some essential principles from quantum theory, both being the most reliable theories we have, it is recommended to proceed with caution and search more conservative solutions. These paradoxes are revisited here, as well as the black hole complementarity and the firewall proposals, with an emphasis on the less obvious assumptions. Some arguments from the literature are reviewed, and new counterarguments are presented. Some less considered less radical possibilities are discussed, and a conservative solution, which is more consistent with both the principle of equivalence from general relativity and the unitarity from quantum theory, is discussed.'}],
 u'acquisition_source': {u'date': u'2018-10-10T12:30:06.313219',
                         u'method': u'Hindawi',
                         u'source': u'Hindawi',
                         u'submission_number': u'713786accc7711e8af9e02163e01809a'},
 u'additional_files': [{u'access': u'INSPIRE-HIDDEN',
                        u'description': u'HINDAWI',
                        u'type': u'Fulltext',
                        u'url': u'http://downloads.hindawi.com/journals/ahep/2018/4130417.xml'}],
 u'arxiv_eprints': [{u'value': u'arXiv:1807.05864v1'}],
 u'authors': [{u'affiliations': [{u'country': u'Romania',
                                  u'value': u'Department of Theoretical Physics, National Institute of Physics and Nuclear Engineering \u2013 Horia Hulubei, Bucharest, Romania'}],
               u'full_name': u'Stoica, Ovidiu Cristinel',
               u'given_names': u'Ovidiu Cristinel',
               u'orcid': u'0000-0002-2765-1562',
               u'raw_name': u'Stoica, Ovidiu Cristinel',
               u'surname': u'Stoica'}],
 u'collections': [{u'primary': u'Advances in High Energy Physics'}],
 u'control_number': u'43025',
 u'copyright': [{u'holder': u'',
                 u'material': u'',
                 u'statement': u'Copyright \xa9 2018 Ovidiu Cristinel Stoica.',
                 u'year': u'2018'}],
 u'dois': [{u'value': u'10.1155/2018/4130417'}],
 u'earliest_date': u'2018-10-10',
 u'file_urls': [u'http://downloads.hindawi.com/journals/ahep/2018/4130417.pdf',
                u'http://downloads.hindawi.com/journals/ahep/2018/4130417.a.pdf'],
 u'files': [{u'checksum': u'8c329dea8584d00c850e6080d4ff2958',
             u'path': u'full/0db88aed11daf6e003416ae1f02309557cabdd18.pdf',
             u'url': u'http://downloads.hindawi.com/journals/ahep/2018/4130417.pdf'},
            {u'checksum': u'9e282dab0b4d4af817e829271916a1c2',
             u'path': u'full/a006a6db54ff60dc63c07069c77100d28b3a1457.pdf',
             u'url': u'http://downloads.hindawi.com/journals/ahep/2018/4130417.a.pdf'}],
 u'imprints': [{u'date': u'2018-10-10', u'publisher': u'Hindawi'}],
 u'license': [{u'license': u'CC-BY-3.0',
               u'url': u'http://creativecommons.org/licenses/by/3.0/'}],
 u'page_nr': [u'16'],
 u'publication_info': [{u'artid': u'',
                        u'journal_issue': u'',
                        u'journal_title': u'Advances in High Energy Physics',
                        u'journal_volume': u'',
                        u'note': u'',
                        u'page_end': u'',
                        u'page_start': u'4130417',
                        u'pubinfo_freetext': u'',
                        u'year': 2018}],
 u'record_creation_date': u'2018-10-10T09:30:28.748623',
 u'titles': [{u'source': u'Hindawi',
              u'subtitle': u'',
              u'title': u'Revisiting the Black Hole Entropy and the Information Paradox'}]}</pre>
## JSON Schema
Schema describing JSON used to export data from the repository is available here: http://beta.scoap3.org/schemas/hep.json.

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
    <td><b>arxiv_eprints</b></td>
    <td>list of arXiv IDs<br>
    <i>value</i> - arXiv ID</td>
  </tr>
<tr>
    <td><b>authors</b></td>
    <td>information about articles authors<br>
    <i>full-name</i> - full name of the author<br>
<i>given-names</i> - given names of the author<br>
<i>orcid</i> - ORCID number<br>
<i>raw-name</i> - authors name as in the metadata<br>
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
    <td><b>earliest_date</b></td>
    <td>the earliest date of the record in the repository (delivery date)</td>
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
<td><b>page_nr</b></td>
    <td>number of pages</td>
</tr>
<tr>
<td><b>publication_info</b></td>
    <td>bibliographic information about article<br>
<i>artid</i> - publishers article ID<br>
<i>journal_issue</i> - issue of journal<br>
<i>journal_title</i> - title of journal<br>
<i>journal_volume</i> - volume of journal<br>
<i>note</i> - publication notes<br>
<i>page_end</i> - ending page of article<br>
<i>page_start</i> - starting page of article<br>
<i>pubinfo_freetext</i> - publication infomrmation<br>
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

# Downloading files
Files can be downloaded one-by-one only. Links to files can be constructed in the following way: `https://beta.scoap3.org/api/files/` + `bucket` + `/` + `key`

Links (for the same record as in the example) will look like this:
* https://beta.scoap3.org/api/files/0369e325-67fc-4abe-bde3-d0d6c7387836/10.1155/2018/4130417.pdf
* https://beta.scoap3.org/api/files/0369e325-67fc-4abe-bde3-d0d6c7387836/10.1155/2018/4130417.xml