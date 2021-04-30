## Known Issues
In December our pdf scraper removed values for facilities where deaths [did not happen](http://104.131.72.50:3838/scraper_data/raw_files/2020-12-02_colorado.pdf). As a consequence some death values were mis-attributed to a facility. This issue started December 2nd and was resolved on the 16th. Note that after 2021-01-15 CO stopped reporting for the facility Skyline Correctional Center.

The Colorado DOC notes the following about facility-level cumulative cases: 
> These numbers reflect the number of inmates that tested positive while assigned to each facility. The same inmate may be counted more than once at different facilities if they tested positive at different facilities (although transportation is extremely limited it may be necessary at some times).

As a result, the sum of `Residents.Confirmed` across facilities is slightly higher than the statewide number of distinct positives reported (8,922 vs. 8,904 as of May 2021). 

## Data Updates 

#### February 2021 
We began scraping systemwide vaccine data for incarcerated people and staff under the Name `STATEWIDE`. The agency reports an ambiguous vaccination number and doesn't define whether it refers to the number of individuals vaccinated or doses administered. 
* `Residents.Vadmin`: Inmate Vaccinations
* `Staff.Vadmin`: Staff Vaccinations 