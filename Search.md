The search tool on the repository website has similar features as the [API search](https://github.com/SCOAP3/scoap3-next/wiki/API-documentation) with an important improvement, a user-friendly interface. 

### Search by journal
To get wanted result there are two possibilities
* Browsing an articles from a given journal by selecting the journal on the main page or later from the menu on the left.
* Enter the name of the journal as a query: `journal:"Acta Physica Polonica B"` or with abbreviation `journal:APPB`.

### By date
* The date label in the search text. Example: `date:2019-01-02`. 
* Ranges (e.g. every article after 2019. 01. 01): `date:>2019-01-01`. 

Note: `date:2019` is equivalent to `date:2019-01-01`.

### By year
After selecting a journal or entering a search text, it is the easiest to select the desired years from the year selector on the left. It is also possible to:
* Select a year range e.g.
* Use the year label in the search text, e.g.: `year:2019`. 
* Use range search here, e.g. all articles published in 2017 or later: `year:>=2017`.

### By country
* Select the desired countries from the list. 
* Other possibility is to use the search text, e.g. `country:Hugnary`.

Note: only articles that have affiliation with all selected countries will be displayed. The list of available countries always depends on the current results, so if there is no article associated with a country that country won't be displayed in the filter.

### By author
Add desired author to the search text as e.g. `author:"John Doe"`.

### By author count
Not supported yet.

### By author affiliation
Use the `affiliation` label to look for specific affiliations, e.g. `affiliation:"University of Oklahoma"`.

### By doi
Add desired doi to the search text, e.g. `doi:"10.1016/j.physletb.2018.01.002"`.

### By arXiv
Search directly with the arXiv ID, without additional labels, e.g. `1808.02380`. 

### Advanced searches
If there is more then one phrase in the search text, those will be connected with logical `AND`.
* E.g. articles that are affiliated with Hungary and China. 
  * `country:Hungary country:China`
  * `country:Hungary AND country:China`
It is also possible to use the logical `OR` keyword if needed.
    • E.g. articles that are affiliated with Hungary or China. `country:Hungary OR country:China` 

Note: keywords are case-sensitive.