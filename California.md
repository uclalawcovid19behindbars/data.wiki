## Known Issues

CA has had more than 20 facilities have declining case counts which should not happen. Below are two examples of two of the larger drops in cases.

![CA](https://i.imgur.com/GmvnEpf.png)

## Data Updates 

#### January 2021 
We began scraping statewide totals for vaccine data for incarcerated people and staff. Initially, the agency only reported the number of staff and incarcerated individuals who received a first dose through systemwide totals. We reported this as `Residents.Initiated` and `Staff.Initiated` under the Name `STATEWIDE`. 

#### April 2021 

CDCR added facility-level vaccination data for both incarcerated people and staff to its COVID-19 tracking dashboard. The agency also began reporting facility-level resident and staff population data with this update, which we began scraping (we had previously been scraping resident population data from weekly population reports [here](https://www.cdcr.ca.gov/research/population-reports-2/)). We're currently reporting vaccine data in the following way: 
* `Residents.Initiated`: Incarcerated people partially vaccinated + Incarcerated people fully vaccinated 
* `Residents.Completed`: Incarcerated people fully vaccinated 
* `Staff.Initiated`: Staff partially vaccinated + Staff fully vaccinated 
* `Staff.Completed`: Staff fully vaccinated 