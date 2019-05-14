The search tool available on the repository website is a friendly UI for [API search](https://github.com/SCOAP3/scoap3-next/wiki/API-documentation). There are typically a few ways to get the expected results for all kind of searches. Below you can find a guide to most of them.

### Search by journal
* Select a journal name from the list of journals on the main page, or
* On the search results page, select a `Journal` filter from the facet on the left hand side,or
* Enter the name of the journal as a query using `journal` keyword:
  * `journal:"Acta Physica Polonica B"`,
  * or using abbreviation `journal:APPB`.

### Search by year
* Enter the desired year as a query using `year` keyword:
  * `year:2019`,
  * or a range search: `year:>=2017` - all articles published in 2017 or later
* On the search results page, use a `Year` filter from the facet on the left hand side - this supports a single year or a range.

### Search by date
* Enter the desired date as a query using `date` keyword:
  * `date:2019-01-02`,
  * or a range search: `date:>2018-01-01` - all articles after 1st of January 2018

Note: `date:2019` is equivalent to `date:2019-01-01`.

### Search by country
* On the main page select tab SCOAP3 partner countries and select one of the countries on the list, or
* on the results page, use a Country filter from the facet on the left hand side - this supports multiple selections.
* Enter the desired country as a query using `country` keyword: `country:Hugnary` or `country:USA`

Note: only articles that have affiliation with all selected countries will be displayed. The list of available countries (visible in facets) always depends on the current results, so if there is no article associated with a country that country won't be displayed in the filter.

### Search by author
Enter the desired author as a query using `author` keyword: `author:"John Doe"`.

### Search by author count
Not supported yet.

### Search by author affiliation
Enter the desired affiliation as a query using `affiliation` keyword: `affiliation:"University of Oklahoma"`.

### Search by DOI
Enter the desired DOI as a query using `doi` keyword: `doi:"10.1016/j.physletb.2018.01.002"`.

### Search by arXiv
Search directly with the arXiv ID, without additional keywords: `1808.02380`. 

### Advanced searches
If there is more than one phrase in the search text, those will be connected with logical `AND`.
* articles that are affiliated with Hungary and China. 
  * `country:Hungary country:China`
  * `country:Hungary AND country:China`
It is also possible to use the logical `OR` keyword if needed.
* articles that are affiliated with Hungary or China: `country:Hungary OR country:China` 

Note: keywords are case-sensitive.