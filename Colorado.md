## Known Issues

In December our pdf scraper removed values for facilities where deaths [did not happen](http://104.131.72.50:3838/scraper_data/raw_files/2020-12-02_colorado.pdf). As a consequence some death values were mis-attributed to a facility. This issue started December 2nd and was resolved on the 16th. Note that after 2021-01-15 CO stopped reporting for the facility Skyline Correctional Center.

## Data Updates 

#### February 2021 
We began scraping systemwide vaccine data for incarcerated people and staff under the Name `STATEWIDE`. The agency reports an ambiguous vaccination number and doesn't define whether it refers to the number of individuals vaccinated or doses administered. 
* `Residents.Vadmin`: Inmate Vaccinations
* `Staff.Vadmin`: Staff Vaccinations 