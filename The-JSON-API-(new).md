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
  "count": 3374,
  "next": "https://backend.scoap3.org/api/search/article/?count=1&format=json&page=2&search=higgs",
  "previous": null,
  "facets": {
    "_filter_publication_year": {
      "doc_count": 3374,
      "publication_year": {
        "buckets": [
          {
            "key_as_string": "2014-01-01T00:00:00.000Z",
            "key": 1388534400000,
            "doc_count": 313
          },
          {
            "key_as_string": "2015-01-01T00:00:00.000Z",
            "key": 1420070400000,
            "doc_count": 299
          },
          {
            "key_as_string": "2016-01-01T00:00:00.000Z",
            "key": 1451606400000,
            "doc_count": 301
          },
          {
            "key_as_string": "2017-01-01T00:00:00.000Z",
            "key": 1483228800000,
            "doc_count": 231
          },
          {
            "key_as_string": "2018-01-01T00:00:00.000Z",
            "key": 1514764800000,
            "doc_count": 378
          },
          {
            "key_as_string": "2019-01-01T00:00:00.000Z",
            "key": 1546300800000,
            "doc_count": 340
          },
          {
            "key_as_string": "2020-01-01T00:00:00.000Z",
            "key": 1577836800000,
            "doc_count": 320
          },
          {
            "key_as_string": "2021-01-01T00:00:00.000Z",
            "key": 1609459200000,
            "doc_count": 310
          },
          {
            "key_as_string": "2022-01-01T00:00:00.000Z",
            "key": 1640995200000,
            "doc_count": 300
          },
          {
            "key_as_string": "2023-01-01T00:00:00.000Z",
            "key": 1672531200000,
            "doc_count": 284
          },
          {
            "key_as_string": "2024-01-01T00:00:00.000Z",
            "key": 1704067200000,
            "doc_count": 293
          },
          {
            "key_as_string": "2025-01-01T00:00:00.000Z",
            "key": 1735689600000,
            "doc_count": 5
          }
        ]
      }
    },
    "_filter_country": {
      "doc_count": 3374,
      "country": {
        "doc_count_error_upper_bound": 0,
        "sum_other_doc_count": 0,
        "buckets": [
          {
            "key": "-",
            "doc_count": 58
          },
          {
            "key": "Algeria",
            "doc_count": 7
          },
          {
            "key": "Argentina",
            "doc_count": 227
          },
          {
            "key": "Armenia",
            "doc_count": 266
          },
          {
            "key": "Australia",
            "doc_count": 332
          },
          {
            "key": "Austria",
            "doc_count": 389
          },
          {
            "key": "Azerbaijan",
            "doc_count": 184
          },
          {
            "key": "Bangladesh",
            "doc_count": 2
          },
          {
            "key": "Belarus",
            "doc_count": 272
          },
          {
            "key": "Belgium",
            "doc_count": 256
          },
          {
            "key": "Bosnia and Herzegovina",
            "doc_count": 5
          },
          {
            "key": "Brazil",
            "doc_count": 469
          },
          {
            "key": "Bulgaria",
            "doc_count": 228
          },
          {
            "key": "CERN",
            "doc_count": 559
          },
          {
            "key": "Canada",
            "doc_count": 283
          },
          {
            "key": "Chile",
            "doc_count": 247
          },
          {
            "key": "China",
            "doc_count": 826
          },
          {
            "key": "Colombia",
            "doc_count": 372
          },
          {
            "key": "Costa Rica",
            "doc_count": 1
          },
          {
            "key": "Croatia",
            "doc_count": 187
          },
          {
            "key": "Cyprus",
            "doc_count": 178
          },
          {
            "key": "Czechia",
            "doc_count": 389
          },
          {
            "key": "Denmark",
            "doc_count": 242
          },
          {
            "key": "Ecuador",
            "doc_count": 144
          },
          {
            "key": "Egypt",
            "doc_count": 193
          },
          {
            "key": "Estonia",
            "doc_count": 199
          },
          {
            "key": "Finland",
            "doc_count": 221
          },
          {
            "key": "France",
            "doc_count": 582
          },
          {
            "key": "Georgia",
            "doc_count": 367
          },
          {
            "key": "Germany",
            "doc_count": 983
          },
          {
            "key": "Greece",
            "doc_count": 386
          },
          {
            "key": "Guatemala",
            "doc_count": 1
          },
          {
            "key": "Hong Kong",
            "doc_count": 196
          },
          {
            "key": "Hungary",
            "doc_count": 237
          },
          {
            "key": "India",
            "doc_count": 407
          },
          {
            "key": "Indonesia",
            "doc_count": 4
          },
          {
            "key": "Iran",
            "doc_count": 219
          },
          {
            "key": "Ireland",
            "doc_count": 188
          },
          {
            "key": "Israel",
            "doc_count": 234
          },
          {
            "key": "Italy",
            "doc_count": 672
          },
          {
            "key": "JINR",
            "doc_count": 283
          },
          {
            "key": "Japan",
            "doc_count": 504
          },
          {
            "key": "Kazakhstan",
            "doc_count": 2
          },
          {
            "key": "Kuwait",
            "doc_count": 59
          },
          {
            "key": "Kyrgyz Republic",
            "doc_count": 2
          },
          {
            "key": "Latvia",
            "doc_count": 118
          },
          {
            "key": "Lithuania",
            "doc_count": 180
          },
          {
            "key": "Luxembourg",
            "doc_count": 1
          },
          {
            "key": "Malaysia",
            "doc_count": 206
          },
          {
            "key": "Mexico",
            "doc_count": 211
          },
          {
            "key": "Mongolia",
            "doc_count": 19
          },
          {
            "key": "Montenegro",
            "doc_count": 85
          },
          {
            "key": "Morocco",
            "doc_count": 235
          },
          {
            "key": "Netherlands",
            "doc_count": 239
          },
          {
            "key": "New Zealand",
            "doc_count": 161
          },
          {
            "key": "Norway",
            "doc_count": 213
          },
          {
            "key": "Pakistan",
            "doc_count": 188
          },
          {
            "key": "Palestine",
            "doc_count": 56
          },
          {
            "key": "Peru",
            "doc_count": 1
          },
          {
            "key": "Philippines",
            "doc_count": 55
          },
          {
            "key": "Poland",
            "doc_count": 450
          },
          {
            "key": "Portugal",
            "doc_count": 450
          },
          {
            "key": "Puerto Rico",
            "doc_count": 6
          },
          {
            "key": "Qatar",
            "doc_count": 92
          },
          {
            "key": "Romania",
            "doc_count": 215
          },
          {
            "key": "Russia",
            "doc_count": 317
          },
          {
            "key": "Rwanda",
            "doc_count": 3
          },
          {
            "key": "Saudi Arabia",
            "doc_count": 39
          },
          {
            "key": "Serbia",
            "doc_count": 367
          },
          {
            "key": "Slovakia",
            "doc_count": 191
          },
          {
            "key": "Slovenia",
            "doc_count": 202
          },
          {
            "key": "South Africa",
            "doc_count": 200
          },
          {
            "key": "South Korea",
            "doc_count": 413
          },
          {
            "key": "Spain",
            "doc_count": 613
          },
          {
            "key": "Sri Lanka",
            "doc_count": 131
          },
          {
            "key": "Sudan",
            "doc_count": 1
          },
          {
            "key": "Sweden",
            "doc_count": 252
          },
          {
            "key": "Switzerland",
            "doc_count": 554
          },
          {
            "key": "Syria",
            "doc_count": 1
          },
          {
            "key": "Taiwan",
            "doc_count": 500
          },
          {
            "key": "Thailand",
            "doc_count": 192
          },
          {
            "key": "Türkiye",
            "doc_count": 384
          },
          {
            "key": "Ukraine",
            "doc_count": 182
          },
          {
            "key": "United Arab Emirates",
            "doc_count": 82
          },
          {
            "key": "United Kingdom",
            "doc_count": 798
          },
          {
            "key": "United States",
            "doc_count": 1030
          },
          {
            "key": "Uruguay",
            "doc_count": 2
          },
          {
            "key": "Uzbekistan",
            "doc_count": 39
          },
          {
            "key": "Venezuela",
            "doc_count": 1
          },
          {
            "key": "Vietnam",
            "doc_count": 34
          }
        ]
      }
    },
    "_filter_journal": {
      "doc_count": 3374,
      "journal": {
        "doc_count_error_upper_bound": 0,
        "sum_other_doc_count": 0,
        "buckets": [
          {
            "key": "Acta Physica Polonica B",
            "doc_count": 9
          },
          {
            "key": "Advances in High Energy Physics",
            "doc_count": 32
          },
          {
            "key": "Chinese Physics C",
            "doc_count": 59
          },
          {
            "key": "European Physical Journal C",
            "doc_count": 465
          },
          {
            "key": "Journal of Cosmology and Astroparticle Physics",
            "doc_count": 26
          },
          {
            "key": "Journal of High Energy Physics",
            "doc_count": 1398
          },
          {
            "key": "New Journal of Physics",
            "doc_count": 1
          },
          {
            "key": "Nuclear Physics B",
            "doc_count": 130
          },
          {
            "key": "Physical Review C",
            "doc_count": 1
          },
          {
            "key": "Physical Review D",
            "doc_count": 705
          },
          {
            "key": "Physical Review Letters",
            "doc_count": 84
          },
          {
            "key": "Physics Letters B",
            "doc_count": 402
          },
          {
            "key": "Progress of Theoretical and Experimental Physics",
            "doc_count": 62
          }
        ]
      }
    }
  },
  "results": [
    {
      "reception_date": null,
      "article_identifiers": [
        {
          "identifier_type": "DOI",
          "identifier_value": "10.1103/PhysRevD.111.016009"
        },
        {
          "identifier_type": "arXiv",
          "identifier_value": "2411.00314"
        }
      ],
      "_updated_at": "2025-01-14T00:20:28.478217+00:00",
      "copyright": [
        {
          "statement": "Published by the American Physical Society",
          "year": 2025,
          "holder": ""
        }
      ],
      "abstract": "In this paper, the dimensional reduction is applied to the Lee-Wick electrodynamics in which the classical sources are confined on a spatial plane. As result, the Lee-Wick pseudoelectrodynamics is achieved as a nonlocal electromagnetism defined in \u003Cmath\u003E\u003Cmn\u003E1\u003C/mn\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003Cmn\u003E2\u003C/mn\u003E\u003C/math\u003E dimensions. The Abelian Anderson-Higgs mechanism is so introduced in the Lee-Wick pseudo-electrodynamics through a complex scalar sector in \u003Cmath\u003E\u003Cmn\u003E1\u003C/mn\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003Cmn\u003E2\u003C/mn\u003E\u003C/math\u003E dimensions, breaking spontaneously the \u003Cmath\u003E\u003Cmi\u003EU\u003C/mi\u003E\u003Cmo\u003E(\u003C/mo\u003E\u003Cmn\u003E1\u003C/mn\u003E\u003Cmo\u003E)\u003C/mo\u003E\u003C/math\u003E-gauge symmetry of the nonlocal theory. As consequence, the pseudo-Lee-Wick field acquires a light mass, beyond the usual heavy Lee-Wick mass, that is a natural mass parameter of the theory. After the spontaneous symmetry breaking takes place, classical features of the theory are discussed, as the pseudo-Proca-Lee-Wick electrodynamics, with the field equations and conservation laws. The introduction of Lee-Wick fermions also is proposed, in which it opens the discussion of a viable pseudo-Proca-Lee-Wick quantum electrodynamics in \u003Cmath\u003E\u003Cmn\u003E1\u003C/mn\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003Cmn\u003E2\u003C/mn\u003E\u003C/math\u003E dimensions. The unitarity at the tree level of the Lee-Wick pseudo-electrodynamics is discussed through the optical theorem.",
      "id": 91177,
      "first_online_date": null,
      "subtitle": "",
      "related_licenses": [
        {
          "url": "http://creativecommons.org/licenses/by/4.0/",
          "name": "CC-BY-4.0"
        }
      ],
      "publication_info": [
        {
          "journal_volume": "111",
          "journal_issue": "1",
          "journal_title": "Physical Review D",
          "page_start": "",
          "page_end": "",
          "artid": "",
          "volume_year": "2025",
          "journal_issue_date": null,
          "publisher": "APS"
        }
      ],
      "related_materials": [],
      "related_files": [
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/91177/10.1103/PhysRevD.111.016009.pdf",
          "created": "2025-01-13T23:56:22.733940+00:00",
          "updated": "2025-01-13T23:56:22.733952+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/91177/10.1103/PhysRevD.111.016009.xml",
          "created": "2025-01-13T23:56:22.738198+00:00",
          "updated": "2025-01-13T23:56:22.738209+00:00"
        }
      ],
      "article_arxiv_category": [
        {
          "category": "hep-th",
          "primary": true
        }
      ],
      "_created_at": "2025-01-10T16:30:07.709702+00:00",
      "countries": [
        "BR"
      ],
      "title": "Classical features, Anderson-Higgs mechanism, and unitarity in Lee-Wick pseudo-electrodynamics",
      "publication_date": "2025-01-10",
      "doi": "10.1103/PhysRevD.111.016009",
      "acceptance_date": null,
      "authors": [
        {
          "first_name": "M. J.",
          "last_name": "Neves",
          "affiliations": [
            {
              "value": "Departamento de Física, Universidade Federal Rural do Rio de Janeiro, BR 465-07, 23890-971, Seropédica, Rio de Janeiro, Brazil",
              "organization": "",
              "country": {
                "code": "BR",
                "name": "Brazil"
              }
            }
          ]
        }
      ]
    },
    {
      "reception_date": null,
      "article_identifiers": [
        {
          "identifier_type": "DOI",
          "identifier_value": "10.1103/PhysRevD.111.015004"
        },
        {
          "identifier_type": "arXiv",
          "identifier_value": "2405.16165"
        }
      ],
      "_updated_at": "2025-01-14T00:20:30.344420+00:00",
      "copyright": [
        {
          "statement": "Published by the American Physical Society",
          "year": 2025,
          "holder": ""
        }
      ],
      "abstract": "The vector boson dark matter particles which stem from some broken gauge symmetries usually require some unbroken symmetries to keep them stable. In previous literature, some simplest cases have been discussed, in which the unbroken symmetry is provided by a remnant subgroup of the gauge group. It would be interesting to ask whether all the possible remnant subgroups as well as all the possible coupling forms can be enumerated. Classifying all the Higgs components into different mass degenerate representations to simplify the diagonalization processes is also necessary. Rather than the ambitious target of providing a general solution to all kinds of gauge groups configured with all forms of the Higgs multiplets, in this paper, we concentrate on the case of the \u003Cmath\u003E\u003Cmrow\u003E\u003Cmsub\u003E\u003Cmrow\u003E\u003Cmi\u003ESU\u003C/mi\u003E\u003Cmo\u003E(\u003C/mo\u003E\u003Cmn\u003E2\u003C/mn\u003E\u003Cmo\u003E)\u003C/mo\u003E\u003C/mrow\u003E\u003Cmrow\u003E\u003Cmi\u003ED\u003C/mi\u003E\u003C/mrow\u003E\u003C/msub\u003E\u003C/mrow\u003E\u003C/math\u003E gauge group together with a single Higgs multiplet. We enumerate all possible discrete subgroups that can survive up to \u003Cmath\u003E\u003Cmi\u003En\u003C/mi\u003E\u003Cmo\u003E=\u003C/mo\u003E\u003Cmn\u003E21\u003C/mn\u003E\u003C/math\u003E, where \u003Cmath\u003E\u003Cmi\u003En\u003C/mi\u003E\u003C/math\u003E is the dimension of the Higgs multiplet. We also provide the general algorithms to enumerate all possible renormalizable operators, to write the general forms of the vacuum expectation value (VEV) configurations, and to give the detailed results of all the mass degenerate irreducible representations embedded in the Higgs multiplet.",
      "id": 91185,
      "first_online_date": null,
      "subtitle": "",
      "related_licenses": [
        {
          "url": "http://creativecommons.org/licenses/by/4.0/",
          "name": "CC-BY-4.0"
        }
      ],
      "publication_info": [
        {
          "journal_volume": "111",
          "journal_issue": "1",
          "journal_title": "Physical Review D",
          "page_start": "",
          "page_end": "",
          "artid": "",
          "volume_year": "2025",
          "journal_issue_date": null,
          "publisher": "APS"
        }
      ],
      "related_materials": [],
      "related_files": [
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/91185/10.1103/PhysRevD.111.015004.pdf",
          "created": "2025-01-13T23:56:25.261404+00:00",
          "updated": "2025-01-13T23:56:25.261420+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/91185/10.1103/PhysRevD.111.015004.xml",
          "created": "2025-01-13T23:56:25.265575+00:00",
          "updated": "2025-01-13T23:56:25.265586+00:00"
        }
      ],
      "article_arxiv_category": [
        {
          "category": "hep-ph",
          "primary": true
        },
        {
          "category": "hep-th",
          "primary": false
        }
      ],
      "_created_at": "2025-01-10T16:30:07.957277+00:00",
      "countries": [
        "CN"
      ],
      "title": "General discussions on the SU(2) vector boson dark matter model with a single Higgs multiplet: Lagrangian, discrete subgroups, and scalar classifications",
      "publication_date": "2025-01-10",
      "doi": "10.1103/PhysRevD.111.015004",
      "acceptance_date": null,
      "authors": [
        {
          "first_name": "Chun-Xue",
          "last_name": "Yuan",
          "affiliations": [
            {
              "value": "School of Physics, Sun Yat-Sen University, Guangzhou 510275, China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            }
          ]
        },
        {
          "first_name": "Zhao",
          "last_name": "Zhang",
          "affiliations": [
            {
              "value": "School of Physics, Sun Yat-Sen University, Guangzhou 510275, China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            }
          ]
        },
        {
          "first_name": "Chengfeng",
          "last_name": "Cai",
          "affiliations": [
            {
              "value": "School of Science, Sun Yat-Sen University, Shenzhen 518107, China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            }
          ]
        },
        {
          "first_name": "Yi-Lei",
          "last_name": "Tang",
          "affiliations": [
            {
              "value": "School of Physics, Sun Yat-Sen University, Guangzhou 510275, China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            }
          ]
        },
        {
          "first_name": "Hong-Hao",
          "last_name": "Zhang",
          "affiliations": [
            {
              "value": "School of Physics, Sun Yat-Sen University, Guangzhou 510275, China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            }
          ]
        }
      ]
    },
    {
      "reception_date": null,
      "article_identifiers": [
        {
          "identifier_type": "DOI",
          "identifier_value": "10.1103/PhysRevD.111.015009"
        },
        {
          "identifier_type": "arXiv",
          "identifier_value": "2409.16582"
        }
      ],
      "_updated_at": "2025-01-14T00:20:32.574464+00:00",
      "copyright": [
        {
          "statement": "Published by the American Physical Society",
          "year": 2025,
          "holder": ""
        }
      ],
      "abstract": "In this paper, we study the single production of doubly charged Higgs \u003Cmath\u003E\u003Cmrow\u003E\u003Cmsup\u003E\u003Cmrow\u003E\u003Cmi\u003EH\u003C/mi\u003E\u003C/mrow\u003E\u003Cmrow\u003E\u003Cmo\u003E±\u003C/mo\u003E\u003Cmo\u003E±\u003C/mo\u003E\u003C/mrow\u003E\u003C/msup\u003E\u003C/mrow\u003E\u003C/math\u003E in the type-II seesaw at the high energy muon collider. Compared with the pair production channel \u003Cmath\u003E\u003Cmsup\u003E\u003Cmi\u003Eμ\u003C/mi\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003C/msup\u003E\u003Cmsup\u003E\u003Cmi\u003Eμ\u003C/mi\u003E\u003Cmo\u003E−\u003C/mo\u003E\u003C/msup\u003E\u003Cmo\u003E→\u003C/mo\u003E\u003Cmsup\u003E\u003Cmi\u003EH\u003C/mi\u003E\u003Cmrow\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003C/mrow\u003E\u003C/msup\u003E\u003Cmsup\u003E\u003Cmi\u003EH\u003C/mi\u003E\u003Cmrow\u003E\u003Cmo\u003E−\u003C/mo\u003E\u003Cmo\u003E−\u003C/mo\u003E\u003C/mrow\u003E\u003C/msup\u003E\u003C/math\u003E, the single production channel \u003Cmath\u003E\u003Cmsup\u003E\u003Cmi\u003Eμ\u003C/mi\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003C/msup\u003E\u003Cmsup\u003E\u003Cmi\u003Eμ\u003C/mi\u003E\u003Cmo\u003E−\u003C/mo\u003E\u003C/msup\u003E\u003Cmo\u003E→\u003C/mo\u003E\u003Cmsup\u003E\u003Cmi\u003Eμ\u003C/mi\u003E\u003Cmo\u003E∓\u003C/mo\u003E\u003C/msup\u003E\u003Cmsup\u003E\u003Cmo\u003Eℓ\u003C/mo\u003E\u003Cmo\u003E∓\u003C/mo\u003E\u003C/msup\u003E\u003Cmsup\u003E\u003Cmi\u003EH\u003C/mi\u003E\u003Cmrow\u003E\u003Cmo\u003E±\u003C/mo\u003E\u003Cmo\u003E±\u003C/mo\u003E\u003C/mrow\u003E\u003C/msup\u003E\u003C/math\u003E in principle could probe the mass region above the threshold \u003Cmath\u003E\u003Cmsub\u003E\u003Cmi\u003Em\u003C/mi\u003E\u003Cmsup\u003E\u003Cmi\u003EH\u003C/mi\u003E\u003Cmrow\u003E\u003Cmo\u003E±\u003C/mo\u003E\u003Cmo\u003E±\u003C/mo\u003E\u003C/mrow\u003E\u003C/msup\u003E\u003C/msub\u003E\u003Cmo\u003E&gt;\u003C/mo\u003E\u003Cmsqrt\u003E\u003Cmi\u003Es\u003C/mi\u003E\u003C/msqrt\u003E\u003Cmo\u003E/\u003C/mo\u003E\u003Cmn\u003E2\u003C/mn\u003E\u003C/math\u003E. The single production channel depends on the Yukawa coupling \u003Cmath\u003E\u003Cmi\u003Eh\u003C/mi\u003E\u003C/math\u003E, which is related to the neutrino oscillation parameters. We show that the Majorana phases \u003Cmath\u003E\u003Cmsub\u003E\u003Cmi\u003Eϕ\u003C/mi\u003E\u003Cmn\u003E1\u003C/mn\u003E\u003C/msub\u003E\u003C/math\u003E and \u003Cmath\u003E\u003Cmsub\u003E\u003Cmi\u003Eϕ\u003C/mi\u003E\u003Cmn\u003E2\u003C/mn\u003E\u003C/msub\u003E\u003C/math\u003E have great impact on the individual cross section of the single production. We find that the same sign dilepton signature from \u003Cmath\u003E\u003Cmsup\u003E\u003Cmi\u003EH\u003C/mi\u003E\u003Cmrow\u003E\u003Cmo\u003E±\u003C/mo\u003E\u003Cmo\u003E±\u003C/mo\u003E\u003C/mrow\u003E\u003C/msup\u003E\u003Cmo\u003E→\u003C/mo\u003E\u003Cmsup\u003E\u003Cmo\u003Eℓ\u003C/mo\u003E\u003Cmo\u003E±\u003C/mo\u003E\u003C/msup\u003E\u003Cmsup\u003E\u003Cmo\u003Eℓ\u003C/mo\u003E\u003Cmo\u003E±\u003C/mo\u003E\u003C/msup\u003E\u003C/math\u003E could probe \u003Cmath\u003E\u003Cmsub\u003E\u003Cmi\u003Em\u003C/mi\u003E\u003Cmsup\u003E\u003Cmi\u003EH\u003C/mi\u003E\u003Cmrow\u003E\u003Cmo\u003E±\u003C/mo\u003E\u003Cmo\u003E±\u003C/mo\u003E\u003C/mrow\u003E\u003C/msup\u003E\u003C/msub\u003E\u003Cmo\u003E≲\u003C/mo\u003E\u003Cmn\u003E2.6\u003C/mn\u003E\u003Cmo\u003E(\u003C/mo\u003E\u003Cmn\u003E7.1\u003C/mn\u003E\u003Cmo\u003E)\u003C/mo\u003E\u003Cmtext\u003E \u003C/mtext\u003E\u003Cmtext\u003E \u003C/mtext\u003E\u003Cmi\u003ETeV\u003C/mi\u003E\u003C/math\u003E at the 3 (10) TeV muon collider when the triplet VEV \u003Cmath\u003E\u003Cmsub\u003E\u003Cmi\u003Ev\u003C/mi\u003E\u003Cmi\u003EΔ\u003C/mi\u003E\u003C/msub\u003E\u003Cmo\u003E≲\u003C/mo\u003E\u003Cmn\u003E3\u003C/mn\u003E\u003Cmtext\u003E \u003C/mtext\u003E\u003Cmtext\u003E \u003C/mtext\u003E\u003Cmi\u003EeV\u003C/mi\u003E\u003C/math\u003E.",
      "id": 91194,
      "first_online_date": null,
      "subtitle": "",
      "related_licenses": [
        {
          "url": "http://creativecommons.org/licenses/by/4.0/",
          "name": "CC-BY-4.0"
        }
      ],
      "publication_info": [
        {
          "journal_volume": "111",
          "journal_issue": "1",
          "journal_title": "Physical Review D",
          "page_start": "",
          "page_end": "",
          "artid": "",
          "volume_year": "2025",
          "journal_issue_date": null,
          "publisher": "APS"
        }
      ],
      "related_materials": [],
      "related_files": [
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/91194/10.1103/PhysRevD.111.015009.pdf",
          "created": "2025-01-13T23:56:28.224321+00:00",
          "updated": "2025-01-13T23:56:28.224337+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/91194/10.1103/PhysRevD.111.015009.xml",
          "created": "2025-01-13T23:56:28.228481+00:00",
          "updated": "2025-01-13T23:56:28.228493+00:00"
        }
      ],
      "article_arxiv_category": [
        {
          "category": "hep-ph",
          "primary": true
        },
        {
          "category": "hep-ex",
          "primary": false
        }
      ],
      "_created_at": "2025-01-10T16:30:21.180390+00:00",
      "countries": [
        "CN"
      ],
      "title": "Production of single doubly charged Higgs bosons at muon colliders",
      "publication_date": "2025-01-10",
      "doi": "10.1103/PhysRevD.111.015009",
      "acceptance_date": null,
      "authors": [
        {
          "first_name": "Jie-Cheng",
          "last_name": "Jia",
          "affiliations": [
            {
              "value": "School of Physics and Technology, University of Jinan, Jinan, Shandong 250022, China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            }
          ]
        },
        {
          "first_name": "Zhi-Long",
          "last_name": "Han",
          "affiliations": [
            {
              "value": "School of Physics and Technology, University of Jinan, Jinan, Shandong 250022, China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            }
          ]
        },
        {
          "first_name": "Fei",
          "last_name": "Huang",
          "affiliations": [
            {
              "value": "School of Physics and Technology, University of Jinan, Jinan, Shandong 250022, China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            }
          ]
        },
        {
          "first_name": "Yi",
          "last_name": "Jin",
          "affiliations": [
            {
              "value": "School of Physics and Technology, University of Jinan, Jinan, Shandong 250022, China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            },
            {
              "value": "Guangxi Key Laboratory of Nuclear Physics and Nuclear Technology, Guangxi Normal University, Guilin, Guangxi 541004, China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            }
          ]
        },
        {
          "first_name": "Honglei",
          "last_name": "Li",
          "affiliations": [
            {
              "value": "School of Physics and Technology, University of Jinan, Jinan, Shandong 250022, China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            }
          ]
        }
      ]
    },
    {
      "reception_date": null,
      "article_identifiers": [
        {
          "identifier_type": "DOI",
          "identifier_value": "10.1007/JHEP01(2025)041"
        },
        {
          "identifier_type": "arXiv",
          "identifier_value": "2407.10950"
        }
      ],
      "_updated_at": "2025-01-16T00:38:31.005178+00:00",
      "copyright": [
        {
          "statement": "",
          "year": 2025,
          "holder": "The Author(s)"
        }
      ],
      "abstract": "We present a flavour non-universal extension of the Standard Model combined with the idea of Higgs compositeness. At the TeV scale, the gauge groups SU(2) and U(1) − are assumed to act in a non-universal manner on light- and third-generation fermions, while the Higgs emerges as a pseudo Nambu-Goldstone boson of the spontaneous global symmetry breaking Sp(4) → SU(2) × $$ \\textrm{SU}{(2)}_R^{\\left[3\\right]} $$ , attributed to new strong dynamics. The flavour deconstruction means the couplings of the light families to the composite sector (and therefore the pNGB Higgs) are suppressed by powers of a heavy mass scale (from which the Higgs is nevertheless shielded by compositeness), explaining the flavour puzzle. We present a detailed analysis of the radiatively generated Higgs potential, showing how this intrinsically-flavoured framework has the ingredients to justify the unavoidable tuning in the Higgs potential necessary to separate electroweak and composite scales. This happens for large enough values of the $$ \\textrm{SU}{(2)}_R^{\\left[3\\right]} $$ gauge coupling and light enough flavoured gauge bosons resulting from the deconstruction, whose phenomenology is also investigated. The model is compatible with current experimental bounds and predicts new states at the TeV scale, which are within the reach of near future experimental searches.",
      "id": 91168,
      "first_online_date": null,
      "subtitle": "",
      "related_licenses": [
        {
          "url": "http://creativecommons.org/licenses/by/4.0/",
          "name": "CC-BY-4.0"
        }
      ],
      "publication_info": [
        {
          "journal_volume": "2025",
          "journal_issue": "1",
          "journal_title": "Journal of High Energy Physics",
          "page_start": "1",
          "page_end": "36",
          "artid": "JHEP01(2025)041",
          "volume_year": "2025",
          "journal_issue_date": null,
          "publisher": "Springer"
        }
      ],
      "related_materials": [],
      "related_files": [
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/91168/10.1007/JHEP01(2025)041.xml",
          "created": "2025-01-13T23:56:17.558612+00:00",
          "updated": "2025-01-13T23:56:17.558625+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/91168/10.1007/JHEP01(2025)041_a.pdf",
          "created": "2025-01-13T23:56:17.563382+00:00",
          "updated": "2025-01-13T23:56:17.563394+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/harvested_files/10.1007/JHEP01(2025)041/13130_2025_Article_25280.pdf",
          "created": "2025-01-14T03:34:07.321449+00:00",
          "updated": "2025-01-14T03:34:07.321464+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/harvested_files/10.1007/JHEP01(2025)041/13130_2025_Article_25280.xml.scoap.xml",
          "created": "2025-01-14T03:34:07.325206+00:00",
          "updated": "2025-01-14T03:34:07.325220+00:00"
        }
      ],
      "article_arxiv_category": [
        {
          "category": "hep-ph",
          "primary": true
        }
      ],
      "_created_at": "2025-01-10T15:30:18.516679+00:00",
      "countries": [
        "CH"
      ],
      "title": "Flavour deconstructing the composite Higgs",
      "publication_date": "2025-01-08",
      "doi": "10.1007/JHEP01(2025)041",
      "acceptance_date": null,
      "authors": [
        {
          "first_name": "Sebastiano",
          "last_name": "Covone",
          "affiliations": [
            {
              "value": "Physik-Institut, Universität Zürich, Zürich, CH 8057, Switzerland",
              "organization": "Physik-Institut, Universität Zürich",
              "country": {
                "code": "CH",
                "name": "Switzerland"
              }
            }
          ],
          "orcid": "0009-0001-4356-0708"
        },
        {
          "first_name": "Joe",
          "last_name": "Davighi",
          "affiliations": [
            {
              "value": "Theoretical Physics Department, CERN, Geneva, 1211, Switzerland",
              "organization": "Theoretical Physics Department, CERN",
              "country": {
                "code": "CH",
                "name": "Switzerland"
              }
            }
          ],
          "orcid": "0000-0003-1002-0972"
        },
        {
          "first_name": "Gino",
          "last_name": "Isidori",
          "affiliations": [
            {
              "value": "Physik-Institut, Universität Zürich, Zürich, CH 8057, Switzerland",
              "organization": "Physik-Institut, Universität Zürich",
              "country": {
                "code": "CH",
                "name": "Switzerland"
              }
            }
          ],
          "orcid": "0000-0003-3825-3874"
        },
        {
          "first_name": "Marko",
          "last_name": "Pesut",
          "affiliations": [
            {
              "value": "Physik-Institut, Universität Zürich, Zürich, CH 8057, Switzerland",
              "organization": "Physik-Institut, Universität Zürich",
              "country": {
                "code": "CH",
                "name": "Switzerland"
              }
            }
          ],
          "orcid": "0000-0001-5163-6808"
        }
      ]
    },
    {
      "reception_date": null,
      "article_identifiers": [
        {
          "identifier_type": "DOI",
          "identifier_value": "10.1140/epjc/s10052-024-13692-8"
        }
      ],
      "_updated_at": "2025-01-20T10:02:18.241363+00:00",
      "copyright": [
        {
          "statement": "",
          "year": 2025,
          "holder": "The Author(s)"
        }
      ],
      "abstract": "A comprehensive extension of the ordinary 2-Higgs Doublet Model (2HDM), supplemented by vector-like quarks (VLQs), in the “alignment limit” is presented. In such a scenario, we study the possibility that large hadron collider (LHC) searches for VLQs can profile their nature too, i.e., whether they belong to a singlet, doublet, or triplet representation. To achieve this, we exploit both standard model (SM) decays of VLQs with top-(anti)quark electromagnetic (EM) charge (T), i.e., into b, t quarks and  $$W^\\pm , Z,h$$  \u003Cmath\u003E \u003Cmrow\u003E \u003Cmsup\u003E \u003Cmi\u003EW\u003C/mi\u003E \u003Cmo\u003E±\u003C/mo\u003E \u003C/msup\u003E \u003Cmo\u003E,\u003C/mo\u003E \u003Cmi\u003EZ\u003C/mi\u003E \u003Cmo\u003E,\u003C/mo\u003E \u003Cmi\u003Eh\u003C/mi\u003E \u003C/mrow\u003E \u003C/math\u003E   bosons (which turn out to be suppressed and hence T states can escape existing limits) as well as their exotic decays, i.e., into b, t (and possibly B) quarks and  $$H^\\pm , H, A$$  \u003Cmath\u003E \u003Cmrow\u003E \u003Cmsup\u003E \u003Cmi\u003EH\u003C/mi\u003E \u003Cmo\u003E±\u003C/mo\u003E \u003C/msup\u003E \u003Cmo\u003E,\u003C/mo\u003E \u003Cmi\u003EH\u003C/mi\u003E \u003Cmo\u003E,\u003C/mo\u003E \u003Cmi\u003EA\u003C/mi\u003E \u003C/mrow\u003E \u003C/math\u003E   bosons. We show that quite specific decay patterns emerge in the different VLQ representations so that, depending upon which T signals are accessed at the LHC, one may be able to ascertain the underlying beyond standard model (BSM) structure, especially if mass knowledge of the new fermionic and bosonic sectors can be inferred from (other) data.",
      "id": 90980,
      "first_online_date": null,
      "subtitle": "",
      "related_licenses": [
        {
          "url": "http://creativecommons.org/licenses/by/4.0/",
          "name": "CC-BY-4.0"
        }
      ],
      "publication_info": [
        {
          "journal_volume": "85",
          "journal_issue": "1",
          "journal_title": "European Physical Journal C",
          "page_start": "1",
          "page_end": "28",
          "artid": "s10052-024-13692-8",
          "volume_year": "2025",
          "journal_issue_date": null,
          "publisher": "Springer"
        }
      ],
      "related_materials": [],
      "related_files": [
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/90980/10.1140/epjc/s10052-024-13692-8.xml",
          "created": "2025-01-14T00:33:18.730786+00:00",
          "updated": "2025-01-14T00:33:18.730801+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/90980/10.1140/epjc/s10052-024-13692-8_a.pdf",
          "created": "2025-01-14T00:33:18.734794+00:00",
          "updated": "2025-01-14T00:33:18.734807+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/harvested_files/10.1140/epjc/s10052-024-13692-8/10052_2024_Article_13692.pdf",
          "created": "2025-01-14T02:00:43.843813+00:00",
          "updated": "2025-01-14T02:00:43.843827+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/harvested_files/10.1140/epjc/s10052-024-13692-8/10052_2024_Article_13692.xml.Meta.xml",
          "created": "2025-01-14T02:00:43.847735+00:00",
          "updated": "2025-01-14T02:00:43.847746+00:00"
        }
      ],
      "article_arxiv_category": [],
      "_created_at": "2025-01-03T09:30:22.307687+00:00",
      "countries": [
        "SE",
        "MA",
        "GB",
        "TW"
      ],
      "title": "Anatomy of vector-like top-quark models in the alignment limit of the 2-Higgs Doublet Model Type-II",
      "publication_date": "2025-01-03",
      "doi": "10.1140/epjc/s10052-024-13692-8",
      "acceptance_date": null,
      "authors": [
        {
          "first_name": "A.",
          "last_name": "Arhrib",
          "affiliations": [
            {
              "value": "Department of Physics and CTC, National Tsing Hua University, Hsinchu, 300, Taiwan",
              "organization": "National Tsing Hua University",
              "country": {
                "code": "TW",
                "name": "Taiwan"
              }
            },
            {
              "value": "Faculty of Sciences and Techniques, Abdelmalek Essaadi University, Tangier, Morocco",
              "organization": "Abdelmalek Essaadi University",
              "country": {
                "code": "MA",
                "name": "Morocco"
              }
            }
          ],
          "orcid": "0000-0001-5619-7189"
        },
        {
          "first_name": "R.",
          "last_name": "Benbrik",
          "affiliations": [
            {
              "value": "Polydisciplinary Faculty, Laboratory of Fundamental and Applied Physics, Cadi Ayyad University, Sidi Bouzid, Safi, Morocco",
              "organization": "Cadi Ayyad University",
              "country": {
                "code": "MA",
                "name": "Morocco"
              }
            }
          ],
          "orcid": "0000-0002-5159-0325"
        },
        {
          "first_name": "M.",
          "last_name": "Boukidi",
          "affiliations": [
            {
              "value": "Polydisciplinary Faculty, Laboratory of Fundamental and Applied Physics, Cadi Ayyad University, Sidi Bouzid, Safi, Morocco",
              "organization": "Cadi Ayyad University",
              "country": {
                "code": "MA",
                "name": "Morocco"
              }
            }
          ],
          "orcid": "0000-0001-9961-8772"
        },
        {
          "first_name": "B.",
          "last_name": "Manaut",
          "affiliations": [
            {
              "value": "Polydisciplinary Faculty, Laboratory of Research in Physics and Engineering Sciences, Sultan Moulay Slimane University, Beni Mellal, 23000, Morocco",
              "organization": "Sultan Moulay Slimane University",
              "country": {
                "code": "MA",
                "name": "Morocco"
              }
            }
          ],
          "orcid": "0000-0001-5023-8664"
        },
        {
          "first_name": "S.",
          "last_name": "Moretti",
          "affiliations": [
            {
              "value": "Department of Physics and Astronomy, Uppsala University, Uppsala, 751 20, Sweden",
              "organization": "Uppsala University",
              "country": {
                "code": "SE",
                "name": "Sweden"
              }
            },
            {
              "value": "School of Physics and Astronomy, University of Southampton, Southampton, SO17 1BJ, UK",
              "organization": "University of Southampton",
              "country": {
                "code": "GB",
                "name": "United Kingdom"
              }
            }
          ],
          "orcid": "0000-0002-8601-7246"
        }
      ]
    },
    {
      "reception_date": null,
      "article_identifiers": [
        {
          "identifier_type": "DOI",
          "identifier_value": "10.1103/PhysRevD.110.115045"
        },
        {
          "identifier_type": "arXiv",
          "identifier_value": "2408.03705"
        }
      ],
      "_updated_at": "2025-01-20T09:56:38.837649+00:00",
      "copyright": [
        {
          "statement": "Published by the American Physical Society",
          "year": 2024,
          "holder": ""
        }
      ],
      "abstract": "The ATLAS and CMS collaborations reported a diphoton excess in the invariant mass distribution around the 95.4 GeV with a local significance of \u003Cmath\u003E\u003Cmn\u003E3.1\u003C/mn\u003E\u003Cmi\u003Eσ\u003C/mi\u003E\u003C/math\u003E. Moreover, there is another \u003Cmath\u003E\u003Cmn\u003E2.3\u003C/mn\u003E\u003Cmi\u003Eσ\u003C/mi\u003E\u003C/math\u003E local excess in the \u003Cmath\u003E\u003Cmi\u003Eb\u003C/mi\u003E\u003Cmover\u003E\u003Cmi\u003Eb\u003C/mi\u003E\u003Cmo\u003E¯\u003C/mo\u003E\u003C/mover\u003E\u003C/math\u003E final state at large electron-positron collider in the same mass region. A plausible solution is that the Higgs sector is extended to include an additional Higgs boson with a mass of 95.4 GeV. We study a complex singlet scalar extension of the two-Higgs-doublet model in which the 95.4 GeV Higgs is from the mixing of three \u003Cmath\u003E\u003Cmi\u003EC\u003C/mi\u003E\u003Cmi\u003EP\u003C/mi\u003E\u003C/math\u003E-even Higgs fields. In addition, the extended Higgs potential can achieve spontaneous \u003Cmath\u003E\u003Cmi\u003EC\u003C/mi\u003E\u003Cmi\u003EP\u003C/mi\u003E\u003C/math\u003E-violation at the finite temperature and restore \u003Cmath\u003E\u003Cmi\u003EC\u003C/mi\u003E\u003Cmi\u003EP\u003C/mi\u003E\u003C/math\u003E symmetry at the present temperature of the Universe. We find that the model can simultaneously explain the baryon asymmetry of the Universe, the diphoton and \u003Cmath\u003E\u003Cmi\u003Eb\u003C/mi\u003E\u003Cmover\u003E\u003Cmi\u003Eb\u003C/mi\u003E\u003Cmo\u003E¯\u003C/mo\u003E\u003C/mover\u003E\u003C/math\u003E excesses around the 95.4 GeV while satisfying various relevant constraints including the experiments of collider and electric dipole moment.",
      "id": 90866,
      "first_online_date": null,
      "subtitle": "",
      "related_licenses": [
        {
          "url": "http://creativecommons.org/licenses/by/4.0/",
          "name": "CC-BY-4.0"
        }
      ],
      "publication_info": [
        {
          "journal_volume": "110",
          "journal_issue": "11",
          "journal_title": "Physical Review D",
          "page_start": "",
          "page_end": "",
          "artid": "",
          "volume_year": "2024",
          "journal_issue_date": null,
          "publisher": "APS"
        }
      ],
      "related_materials": [],
      "related_files": [
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/90866/10.1103/PhysRevD.110.115045.pdf",
          "created": "2025-01-14T00:28:24.269502+00:00",
          "updated": "2025-01-14T00:28:24.269517+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/90866/10.1103/PhysRevD.110.115045.xml",
          "created": "2025-01-14T00:28:24.273810+00:00",
          "updated": "2025-01-14T00:28:24.273822+00:00"
        }
      ],
      "article_arxiv_category": [
        {
          "category": "hep-ph",
          "primary": true
        }
      ],
      "_created_at": "2024-12-31T16:30:04.170891+00:00",
      "countries": [
        "CN"
      ],
      "title": "95 GeV Higgs boson and spontaneous \u003Cmath\u003E\u003Cmrow\u003E\u003Cmi\u003EC\u003C/mi\u003E\u003Cmi\u003EP\u003C/mi\u003E\u003C/mrow\u003E\u003C/math\u003E-violation at the finite temperature",
      "publication_date": "2024-12-31",
      "doi": "10.1103/PhysRevD.110.115045",
      "acceptance_date": null,
      "authors": [
        {
          "first_name": "Jing",
          "last_name": "Gao",
          "affiliations": [
            {
              "value": "Department of Physics, Yantai University, Yantai 264005, People’s Republic of China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            }
          ]
        },
        {
          "first_name": "Xiao-Fang",
          "last_name": "Han",
          "affiliations": [
            {
              "value": "Department of Physics, Yantai University, Yantai 264005, People’s Republic of China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            }
          ]
        },
        {
          "first_name": "Jinghong",
          "last_name": "Ma",
          "affiliations": [
            {
              "value": "Department of Physics, Yantai University, Yantai 264005, People’s Republic of China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            }
          ]
        },
        {
          "first_name": "Lei",
          "last_name": "Wang",
          "affiliations": [
            {
              "value": "Department of Physics, Yantai University, Yantai 264005, People’s Republic of China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            }
          ]
        },
        {
          "first_name": "Haotian",
          "last_name": "Xu",
          "affiliations": [
            {
              "value": "Department of Physics, Yantai University, Yantai 264005, People’s Republic of China",
              "organization": "",
              "country": {
                "code": "CN",
                "name": "China"
              }
            }
          ]
        }
      ]
    },
    {
      "reception_date": null,
      "article_identifiers": [
        {
          "identifier_type": "DOI",
          "identifier_value": "10.1016/j.physletb.2024.139229"
        }
      ],
      "_updated_at": "2025-01-20T10:02:16.020439+00:00",
      "copyright": [
        {
          "statement": "The Author(s)",
          "year": 2024,
          "holder": "The Author(s)"
        }
      ],
      "abstract": "This study investigates the realization of R-symmetric Higgs inflation within the framework of no-scale-like supergravity, aiming to elucidate the formation of primordial black holes and observable gravitational waves within a class of GUT models. We explore the possibility of an ultra-slow-roll phase in a hybrid inflation framework, where the GUT Higgs field primarily takes on the role of the inflaton. The amplification of the scalar power spectrum gives rise to scalar-induced gravitational waves and the generation of primordial black holes. The predicted stochastic gravitational wave background falls within the sensitivity range of existing and upcoming gravitational wave detectors, while primordial black holes hold the potential to explain the abundance of dark matter. Furthermore, we highlight the significance of the leading-order nonrenormalizable term in the superpotential of achieving inflationary observables consistent with the latest experimental data. Additionally, the predicted range of the tensor-to-scalar ratio, a key measure of primordial gravitational waves, lies within the observational window of future experiments searching for B-mode polarization patterns in cosmic microwave background data.",
      "id": 90969,
      "first_online_date": null,
      "subtitle": "",
      "related_licenses": [
        {
          "url": "http://creativecommons.org/licenses/by/3.0/",
          "name": "CC-BY-3.0"
        }
      ],
      "publication_info": [
        {
          "journal_volume": "1011 C",
          "journal_issue": "",
          "journal_title": "Physics Letters B",
          "page_start": "",
          "page_end": "",
          "artid": "139229",
          "volume_year": "2024",
          "journal_issue_date": null,
          "publisher": "Elsevier"
        }
      ],
      "related_materials": [],
      "related_files": [
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/90969/10.1016/j.physletb.2024.139229.xml",
          "created": "2025-01-14T00:33:16.123644+00:00",
          "updated": "2025-01-14T00:33:16.123659+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/90969/10.1016/j.physletb.2024.139229.pdf",
          "created": "2025-01-14T00:33:16.127311+00:00",
          "updated": "2025-01-14T00:33:16.127322+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/harvested_files/10.1016/j.physletb.2024.139229/main.pdf",
          "created": "2025-01-14T01:32:25.350404+00:00",
          "updated": "2025-01-14T01:32:25.350438+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/harvested_files/10.1016/j.physletb.2024.139229/main.xml",
          "created": "2025-01-14T01:32:25.354086+00:00",
          "updated": "2025-01-14T01:32:25.354097+00:00"
        }
      ],
      "article_arxiv_category": [],
      "_created_at": "2025-01-02T21:32:53.924628+00:00",
      "countries": [
        "PK"
      ],
      "title": "Exploring primordial black holes and gravitational waves with R-symmetric GUT Higgs inflation",
      "publication_date": "2024-12-31",
      "doi": "10.1016/j.physletb.2024.139229",
      "acceptance_date": null,
      "authors": [
        {
          "first_name": "Nadir",
          "last_name": "Ijaz",
          "affiliations": [
            {
              "value": "Department of Physics, Quaid-i-Azam University, Islamabad 45320, Pakistan",
              "organization": "",
              "country": {
                "code": "PK",
                "name": "Pakistan"
              }
            },
            {
              "value": "Department of Physics, Quaid-i-Azam University, Islamabad 45320, Pakistan",
              "organization": "Department of Physics",
              "country": {
                "code": "PK",
                "name": "Pakistan"
              }
            }
          ],
          "orcid": "0009-0007-2972-4511"
        },
        {
          "first_name": "Mansoor Ur",
          "last_name": "Rehman",
          "affiliations": [
            {
              "value": "Department of Physics, Quaid-i-Azam University, Islamabad 45320, Pakistan",
              "organization": "",
              "country": {
                "code": "PK",
                "name": "Pakistan"
              }
            },
            {
              "value": "Department of Physics, Quaid-i-Azam University, Islamabad 45320, Pakistan",
              "organization": "Department of Physics",
              "country": {
                "code": "PK",
                "name": "Pakistan"
              }
            }
          ],
          "orcid": "0000-0002-1780-1571"
        }
      ]
    },
    {
      "reception_date": null,
      "article_identifiers": [
        {
          "identifier_type": "DOI",
          "identifier_value": "10.1007/JHEP12(2024)220"
        },
        {
          "identifier_type": "arXiv",
          "identifier_value": "2408.03252"
        }
      ],
      "_updated_at": "2025-01-14T07:23:10.129873+00:00",
      "copyright": [
        {
          "statement": "",
          "year": 2024,
          "holder": "The Author(s)"
        }
      ],
      "abstract": "We consider the renormalization group equations within the Standard Model Effective Field Theory and compute two-loop contributions proportional to the top quark Yukawa coupling for the operator generating an effective Higgs-gluon coupling, focusing on the Yukawa-like operator. These two-loop running effects are relevant for processes where the effective Higgs-gluon coupling contributes at a lower loop order compared to the Standard Model contribution and where a dynamical scale choice is adopted. Such a situation arises, for instance, in the Higgs transverse momentum distribution and Higgs pair production. We investigate the phenomenological impact of our computations on these two processes and find that the two-loop contributions are significant and can lead to deviations of up to 20% in the scenarios we consider.",
      "id": 91014,
      "first_online_date": null,
      "subtitle": "",
      "related_licenses": [
        {
          "url": "http://creativecommons.org/licenses/by/4.0/",
          "name": "CC-BY-4.0"
        }
      ],
      "publication_info": [
        {
          "journal_volume": "2024",
          "journal_issue": "12",
          "journal_title": "Journal of High Energy Physics",
          "page_start": "1",
          "page_end": "25",
          "artid": "JHEP12(2024)220",
          "volume_year": "2024",
          "journal_issue_date": null,
          "publisher": "Springer"
        }
      ],
      "related_materials": [],
      "related_files": [
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/91014/10.1007/JHEP12(2024)220.xml",
          "created": "2025-01-13T23:50:54.937611+00:00",
          "updated": "2025-01-13T23:50:54.937623+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/91014/10.1007/JHEP12(2024)220_a.pdf",
          "created": "2025-01-13T23:50:54.942095+00:00",
          "updated": "2025-01-13T23:50:54.942107+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/harvested_files/10.1007/JHEP12(2024)220/13130_2024_Article_25229.pdf",
          "created": "2025-01-14T03:15:11.715505+00:00",
          "updated": "2025-01-14T03:15:11.715520+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/harvested_files/10.1007/JHEP12(2024)220/13130_2024_Article_25229.xml.scoap.xml",
          "created": "2025-01-14T03:15:11.720930+00:00",
          "updated": "2025-01-14T03:15:11.720944+00:00"
        }
      ],
      "article_arxiv_category": [
        {
          "category": "hep-ph",
          "primary": true
        }
      ],
      "_created_at": "2025-01-04T12:30:16.907056+00:00",
      "countries": [
        "DE",
        "IT"
      ],
      "title": "Two-loop running effects in Higgs physics in Standard Model Effective Field Theory",
      "publication_date": "2024-12-30",
      "doi": "10.1007/JHEP12(2024)220",
      "acceptance_date": null,
      "authors": [
        {
          "first_name": "Stefano",
          "last_name": "Noi",
          "affiliations": [
            {
              "value": "Institute for Theoretical Physics, Karlsruhe Institute of Technology, Wolfgang-Gaede-Str. 1, Karlsruhe, 76131, Germany",
              "organization": "Institute for Theoretical Physics, Karlsruhe Institute of Technology",
              "country": {
                "code": "DE",
                "name": "Germany"
              }
            },
            {
              "value": "Dipartimento di Fisica e Astronomia “G. Galilei”, Università di Padova, and Istituto Nazionale di Fisica Nucleare, Sezione di Padova, Padova, I-35131, Italy",
              "organization": "Università di Padova, and Istituto Nazionale di Fisica Nucleare, Sezione di Padova",
              "country": {
                "code": "IT",
                "name": "Italy"
              }
            }
          ],
          "orcid": "0000-0002-1140-4073"
        },
        {
          "first_name": "Ramona",
          "last_name": "Gröber",
          "affiliations": [
            {
              "value": "Dipartimento di Fisica e Astronomia “G. Galilei”, Università di Padova, and Istituto Nazionale di Fisica Nucleare, Sezione di Padova, Padova, I-35131, Italy",
              "organization": "Università di Padova, and Istituto Nazionale di Fisica Nucleare, Sezione di Padova",
              "country": {
                "code": "IT",
                "name": "Italy"
              }
            }
          ],
          "orcid": "0000-0002-1873-6230"
        },
        {
          "first_name": "Manoj",
          "last_name": "Mandal",
          "affiliations": [
            {
              "value": "Dipartimento di Fisica e Astronomia “G. Galilei”, Università di Padova, and Istituto Nazionale di Fisica Nucleare, Sezione di Padova, Padova, I-35131, Italy",
              "organization": "Università di Padova, and Istituto Nazionale di Fisica Nucleare, Sezione di Padova",
              "country": {
                "code": "IT",
                "name": "Italy"
              }
            }
          ],
          "orcid": "0000-0003-0850-7685"
        }
      ]
    },
    {
      "reception_date": null,
      "article_identifiers": [
        {
          "identifier_type": "DOI",
          "identifier_value": "10.1103/PhysRevD.110.113011"
        },
        {
          "identifier_type": "arXiv",
          "identifier_value": "2408.01068"
        }
      ],
      "_updated_at": "2025-01-20T09:53:49.404922+00:00",
      "copyright": [
        {
          "statement": "Published by the American Physical Society",
          "year": 2024,
          "holder": ""
        }
      ],
      "abstract": "We study Higgs boson production at \u003Cmath\u003E\u003Cmsup\u003E\u003Cmi\u003Eμ\u003C/mi\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003C/msup\u003E\u003Cmsup\u003E\u003Cmi\u003Eμ\u003C/mi\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003C/msup\u003E\u003C/math\u003E colliders at high energy. Since both initial-state particles are positively charged, there is no \u003Cmath\u003E\u003Cmi\u003EW\u003C/mi\u003E\u003C/math\u003E boson fusion at the leading order, as it requires a \u003Cmath\u003E\u003Cmsup\u003E\u003Cmi\u003EW\u003C/mi\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003C/msup\u003E\u003Cmsup\u003E\u003Cmi\u003EW\u003C/mi\u003E\u003Cmo\u003E−\u003C/mo\u003E\u003C/msup\u003E\u003C/math\u003E pair. However, we find that the cross section of the higher-order, \u003Cmath\u003E\u003Cmi\u003Eγ\u003C/mi\u003E\u003C/math\u003E-and \u003Cmath\u003E\u003Cmi\u003EZ\u003C/mi\u003E\u003C/math\u003E-mediated \u003Cmath\u003E\u003Cmi\u003EW\u003C/mi\u003E\u003C/math\u003E boson fusion process is large at high center-of-mass energies \u003Cmath\u003E\u003Cmsqrt\u003E\u003Cmi\u003Es\u003C/mi\u003E\u003C/msqrt\u003E\u003C/math\u003E, growing as \u003Cmath\u003E\u003Cmo\u003E(\u003C/mo\u003E\u003Cmi\u003Elog\u003C/mi\u003E\u003Cmi\u003Es\u003C/mi\u003E\u003Cmsup\u003E\u003Cmo\u003E)\u003C/mo\u003E\u003Cmn\u003E3\u003C/mn\u003E\u003C/msup\u003E\u003C/math\u003E. This is in contrast to the \u003Cmath\u003E\u003Cmi\u003Elog\u003C/mi\u003E\u003Cmi\u003Es\u003C/mi\u003E\u003C/math\u003E behavior of the leading-order \u003Cmath\u003E\u003Cmi\u003EW\u003C/mi\u003E\u003C/math\u003E boson fusion. Thus, even though it is a higher-order process, the rate of Higgs boson production for 10 TeV energies at \u003Cmath\u003E\u003Cmsup\u003E\u003Cmi\u003Eμ\u003C/mi\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003C/msup\u003E\u003Cmsup\u003E\u003Cmi\u003Eμ\u003C/mi\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003C/msup\u003E\u003C/math\u003E colliders with polarized beams can be as high as about half of the one at \u003Cmath\u003E\u003Cmsup\u003E\u003Cmi\u003Eμ\u003C/mi\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003C/msup\u003E\u003Cmsup\u003E\u003Cmi\u003Eμ\u003C/mi\u003E\u003Cmo\u003E−\u003C/mo\u003E\u003C/msup\u003E\u003C/math\u003E colliders, assuming the same integrated luminosity. To calculate the cross section of this process accurately, we carefully treat the collinear emission of the photon in the intermediate state. The thereby obtained large cross section furthermore shows the significance of Higgs production with an extra \u003Cmath\u003E\u003Cmi\u003EW\u003C/mi\u003E\u003C/math\u003E boson in the final state also at \u003Cmath\u003E\u003Cmsup\u003E\u003Cmi\u003Eμ\u003C/mi\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003C/msup\u003E\u003Cmsup\u003E\u003Cmi\u003Eμ\u003C/mi\u003E\u003Cmo\u003E−\u003C/mo\u003E\u003C/msup\u003E\u003C/math\u003E and \u003Cmath\u003E\u003Cmsup\u003E\u003Cmi\u003Ee\u003C/mi\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003C/msup\u003E\u003Cmsup\u003E\u003Cmi\u003Ee\u003C/mi\u003E\u003Cmo\u003E−\u003C/mo\u003E\u003C/msup\u003E\u003C/math\u003E colliders.",
      "id": 90834,
      "first_online_date": null,
      "subtitle": "",
      "related_licenses": [
        {
          "url": "http://creativecommons.org/licenses/by/4.0/",
          "name": "CC-BY-4.0"
        }
      ],
      "publication_info": [
        {
          "journal_volume": "110",
          "journal_issue": "11",
          "journal_title": "Physical Review D",
          "page_start": "",
          "page_end": "",
          "artid": "",
          "volume_year": "2024",
          "journal_issue_date": null,
          "publisher": "APS"
        }
      ],
      "related_materials": [],
      "related_files": [
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/90834/10.1103/PhysRevD.110.113011.pdf",
          "created": "2025-01-14T00:25:55.912545+00:00",
          "updated": "2025-01-14T00:25:55.912568+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/90834/10.1103/PhysRevD.110.113011.xml",
          "created": "2025-01-14T00:25:55.916704+00:00",
          "updated": "2025-01-14T00:25:55.916716+00:00"
        }
      ],
      "article_arxiv_category": [
        {
          "category": "hep-ph",
          "primary": true
        }
      ],
      "_created_at": "2024-12-30T16:30:11.350543+00:00",
      "countries": [
        "DE",
        "JP"
      ],
      "title": "Higgs boson production at \u003Cmath\u003E\u003Cmrow\u003E\u003Cmsup\u003E\u003Cmrow\u003E\u003Cmi\u003Eμ\u003C/mi\u003E\u003C/mrow\u003E\u003Cmrow\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003C/mrow\u003E\u003C/msup\u003E\u003Cmsup\u003E\u003Cmrow\u003E\u003Cmi\u003Eμ\u003C/mi\u003E\u003C/mrow\u003E\u003Cmrow\u003E\u003Cmo\u003E+\u003C/mo\u003E\u003C/mrow\u003E\u003C/msup\u003E\u003C/mrow\u003E\u003C/math\u003E colliders",
      "publication_date": "2024-12-30",
      "doi": "10.1103/PhysRevD.110.113011",
      "acceptance_date": null,
      "authors": [
        {
          "first_name": "Yu",
          "last_name": "Hamada",
          "affiliations": [
            {
              "value": "Deutsches Elektronen-Synchrotron DESY, Notkestrasse 85, 22607 Hamburg, Germany",
              "organization": "",
              "country": {
                "code": "DE",
                "name": "Germany"
              }
            },
            {
              "value": "Research and Education Center for Natural Sciences, Keio University, 4-1-1 Hiyoshi, Yokohama, Kanagawa 223-8521, Japan",
              "organization": "",
              "country": {
                "code": "JP",
                "name": "Japan"
              }
            }
          ]
        },
        {
          "first_name": "Ryuichiro",
          "last_name": "Kitano",
          "affiliations": [
            {
              "value": "KEK Theory Center, Tsukuba 305-0801, Japan",
              "organization": "",
              "country": {
                "code": "JP",
                "name": "Japan"
              }
            },
            {
              "value": "The Graduate University for Advanced Studies (SOKENDAI), Tsukuba 305-0801, Japan",
              "organization": "",
              "country": {
                "code": "JP",
                "name": "Japan"
              }
            }
          ]
        },
        {
          "first_name": "Ryutaro",
          "last_name": "Matsudo",
          "affiliations": [
            {
              "value": "KEK Theory Center, Tsukuba 305-0801, Japan",
              "organization": "",
              "country": {
                "code": "JP",
                "name": "Japan"
              }
            }
          ]
        },
        {
          "first_name": "Shohei",
          "last_name": "Okawa",
          "affiliations": [
            {
              "value": "KEK Theory Center, Tsukuba 305-0801, Japan",
              "organization": "",
              "country": {
                "code": "JP",
                "name": "Japan"
              }
            }
          ]
        },
        {
          "first_name": "Ryoto",
          "last_name": "Takai",
          "affiliations": [
            {
              "value": "KEK Theory Center, Tsukuba 305-0801, Japan",
              "organization": "",
              "country": {
                "code": "JP",
                "name": "Japan"
              }
            },
            {
              "value": "The Graduate University for Advanced Studies (SOKENDAI), Tsukuba 305-0801, Japan",
              "organization": "",
              "country": {
                "code": "JP",
                "name": "Japan"
              }
            }
          ]
        },
        {
          "first_name": "Hiromasa",
          "last_name": "Takaura",
          "affiliations": [
            {
              "value": "Center for Gravitational Physics and Quantum Information, Yukawa Institute for Theoretical Physics, Kyoto University, Kyoto 606-8502, Japan",
              "organization": "",
              "country": {
                "code": "JP",
                "name": "Japan"
              }
            }
          ]
        },
        {
          "first_name": "Lukas",
          "last_name": "Treuer",
          "affiliations": [
            {
              "value": "KEK Theory Center, Tsukuba 305-0801, Japan",
              "organization": "",
              "country": {
                "code": "JP",
                "name": "Japan"
              }
            },
            {
              "value": "The Graduate University for Advanced Studies (SOKENDAI), Tsukuba 305-0801, Japan",
              "organization": "",
              "country": {
                "code": "JP",
                "name": "Japan"
              }
            }
          ]
        }
      ]
    },
    {
      "reception_date": null,
      "article_identifiers": [
        {
          "identifier_type": "DOI",
          "identifier_value": "10.1103/PhysRevD.110.115038"
        },
        {
          "identifier_type": "arXiv",
          "identifier_value": "2406.12483"
        }
      ],
      "_updated_at": "2025-01-20T09:53:51.651265+00:00",
      "copyright": [
        {
          "statement": "Published by the American Physical Society",
          "year": 2024,
          "holder": ""
        }
      ],
      "abstract": "According to recent measurements, the dark matter magnetic dipole moment is strongly constrained. In the composite Higgs models the magnetic dipole moment of the Dirac dark matter fermion and its mass can be suppressed by the approximate \u003Cmath\u003E\u003Cmi\u003EU\u003C/mi\u003E\u003Cmo\u003E(\u003C/mo\u003E\u003Cmn\u003E1\u003C/mn\u003E\u003Cmo\u003E)\u003C/mo\u003E\u003C/math\u003E symmetry. We consider the \u003Cmath\u003E\u003Cmsub\u003E\u003Cmi\u003EE\u003C/mi\u003E\u003Cmn\u003E6\u003C/mn\u003E\u003C/msub\u003E\u003C/math\u003E inspired composite Higgs model (\u003Cmath\u003E\u003Cmrow\u003E\u003Cmrow\u003E\u003Cmsub\u003E\u003Cmrow\u003E\u003Cmi\u003EE\u003C/mi\u003E\u003C/mrow\u003E\u003Cmrow\u003E\u003Cmn\u003E6\u003C/mn\u003E\u003C/mrow\u003E\u003C/msub\u003E\u003C/mrow\u003E\u003Cmi\u003ECHM\u003C/mi\u003E\u003C/mrow\u003E\u003C/math\u003E) with \u003Cmath\u003E\u003Cmi\u003EU\u003C/mi\u003E\u003Cmo\u003E(\u003C/mo\u003E\u003Cmn\u003E1\u003C/mn\u003E\u003Cmo\u003E)\u003C/mo\u003E\u003C/math\u003E symmetry violating operators, which give rise to dark matter’s mass and coupling constant to Higgs boson. The dependence of the spin-independent dark matter-nucleon scattering cross section on the \u003Cmath\u003E\u003Cmrow\u003E\u003Cmrow\u003E\u003Cmsub\u003E\u003Cmrow\u003E\u003Cmi\u003EE\u003C/mi\u003E\u003C/mrow\u003E\u003Cmrow\u003E\u003Cmn\u003E6\u003C/mn\u003E\u003C/mrow\u003E\u003C/msub\u003E\u003C/mrow\u003E\u003Cmi\u003ECHM\u003C/mi\u003E\u003C/mrow\u003E\u003C/math\u003E parameters is explored. We argue that there are regions of the parameter space which are still safe from all current constraints and may lead to spectacular LHC signatures.",
      "id": 90845,
      "first_online_date": null,
      "subtitle": "",
      "related_licenses": [
        {
          "url": "http://creativecommons.org/licenses/by/4.0/",
          "name": "CC-BY-4.0"
        }
      ],
      "publication_info": [
        {
          "journal_volume": "110",
          "journal_issue": "11",
          "journal_title": "Physical Review D",
          "page_start": "",
          "page_end": "",
          "artid": "",
          "volume_year": "2024",
          "journal_issue_date": null,
          "publisher": "APS"
        }
      ],
      "related_materials": [],
      "related_files": [
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/90845/10.1103/PhysRevD.110.115038.pdf",
          "created": "2025-01-14T00:25:58.697302+00:00",
          "updated": "2025-01-14T00:25:58.697316+00:00"
        },
        {
          "file": "https://scoap3-prod-backend.s3.cern.ch/media/files/90845/10.1103/PhysRevD.110.115038.xml",
          "created": "2025-01-14T00:25:58.701279+00:00",
          "updated": "2025-01-14T00:25:58.701290+00:00"
        }
      ],
      "article_arxiv_category": [
        {
          "category": "hep-ph",
          "primary": true
        },
        {
          "category": "astro-ph.CO",
          "primary": false
        },
        {
          "category": "hep-ex",
          "primary": false
        },
        {
          "category": "hep-th",
          "primary": false
        },
        {
          "category": "nucl-th",
          "primary": false
        }
      ],
      "_created_at": "2024-12-30T16:30:28.857870+00:00",
      "countries": [
        "RU"
      ],
      "title": "Spin-independent interactions of Dirac fermionic dark matter in the composite Higgs models",
      "publication_date": "2024-12-30",
      "doi": "10.1103/PhysRevD.110.115038",
      "acceptance_date": null,
      "authors": [
        {
          "first_name": "M. G.",
          "last_name": "Belyakova",
          "affiliations": [
            {
              "value": "I. E. Tamm Department of Theoretical Physics, Lebedev Physical Institute, Leninsky prospect 53, 119991 Moscow, Russia",
              "organization": "",
              "country": {
                "code": "RU",
                "name": "Russia"
              }
            }
          ]
        },
        {
          "first_name": "R.",
          "last_name": "Nevzorov",
          "affiliations": [
            {
              "value": "I. E. Tamm Department of Theoretical Physics, Lebedev Physical Institute, Leninsky prospect 53, 119991 Moscow, Russia",
              "organization": "",
              "country": {
                "code": "RU",
                "name": "Russia"
              }
            }
          ]
        }
      ]
    }
  ]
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
