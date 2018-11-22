The search on the repository website has similar features as the [API search](https://github.com/SCOAP3/scoap3-next/wiki/API-documentation) with a user-friendly interface.

### Search by journal
* It is possible to browse articles from a given journal by selecting the journal on the main page or later from the menu on the left. 
* Also you can write the name of the journal as a query: `journal:"Acta Physica Polonica B"` or with abbreviation `journal:APPB` as well.

### Search by date
It is possible to use the `date` label in the search text: `date:2019-01-02`. Ranges can also be used, e.g. every article after 2019. 01. 01: `date:>2019-01-01`. Note that `date:2019` is equivalent to `date:2019-01-01`.

### Search by year
* After selecting a journal or entering a search text, it is the easiest to select the desired years from the year selector on the left. It is also possible to select a year range.
* Another possibility is to use the `year` label in the search text: `year:2019`. It is also possible to use range search here, e.g. all articles published in 2017 or later: `year:>=2017`.

### Search by country
* After selecting a journal or entering a search text, it is the easiest to select the desired countries from the lest. Note that only articles that have affiliation with *all* selected countries will be displayed. The list of available countries always depends on the current results, so if there is no article associated with a country that country won't be displayed in the filter.
* Also you can use the search text, e.g. `country:Hugnary`.

### Search by author
Add desired author to the search text as `author:"John Doe"`.

### Search by author count
Not supported yet.

### Search by author affiliation
Use the `affiliation` label to look for specific affiliations, e.g. `affiliation:"University of Oklahoma"`.

### Search by doi
Add desired doi to the search text as `doi:"10.1016/j.physletb.2018.01.002"`.

### Search by arXiv
It is possible just to search directly for the arXiv id without any additional labels: `1808.02380`.
Note: this is not available for all articles.

### Advanced searches
* If there is more then one phrase in the search text, those will be connected with logical `AND`. If a logical or is needed, then it is possible to use the `OR` keyword explicitly (note that these keywords are case-sensitive).
  * `country:Hungary country:China`: articles that are affiliated with Hungary *and* China.
  * `country:Hungary AND country:China`: same as previous one.
  * `country:Hungary OR country:China`: articles that are affiliated with Hungary *or* China.