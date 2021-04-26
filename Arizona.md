## Known Issues

Death values will decline in Arizona because the agency will remove potential COVID deaths (e.g. see Eyman on the [22nd](http://104.131.72.50:3838/scraper_data/raw_files/2021-03-22_arizona.html) and the [24th](http://104.131.72.50:3838/scraper_data/raw_files/2021-03-24_arizona.html)). We consider `Residents.Deaths` to be the sum of `Inmates Confirmed Deaths` and `Inmates Potential Deaths`. 

## Data Updates
#### March 2021 
On March 26, the DOC began reporting vaccine data through weekly press release updates [here](https://corrections.az.gov/covid-19-management-updates). They report the number of doses received, doses administered, and doses administered by the state's private prisons. Because of ambiguity in how to interpret these numbers, we are currently not including them in our core dataset. 