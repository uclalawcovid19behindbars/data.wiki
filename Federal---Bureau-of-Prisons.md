## Known Issues 
#### Declining Cumulative Counts
Facilities frequently report declining cumulative counts, particularly for the number of cumulative infections and the number of incarcerated people who have been tested. The BOP says that this is because of releases (i.e. if an inmate is released who was previously listed as positive or recovered, that case will be removed). We continue to collect this data as directly reported by the agency – but these should be treated as a lower bound and are an undercount of the true number of people who have ever tested positive for COVID-19 in BOP custody. In March 2021, the number of people who had been infected who were released outpaced the number of new infections, so the aggregate total number of cumulative infections across the BOP system began declining. 

[[https://i.imgur.com/ZYFBSNB.png|width=500px]] 

## Data Updates 
#### Vaccine Data 
We began scraping vaccination data from the BOP in February 2021. `Residents.Completed` represents `Full Inmate Inoculations Completed` and `Staff.Completed` represents `Full Staff Inoculations Completed`. 

#### Facility Aggregation 
Because vaccination and population data are reported at a higher facility aggregation level than COVID-19 data, we began reporting all facility-level data at the highest granularity reported across COVID, population, and vaccine data in May 2021. For example, `BEAUMONT LOW FCI`, `BEAUMONT LOW FCI-CAMP`,  `BEAUMONT MED FCI`, and `BEAUMONT USP` are aggregated up to `BEAUMONT FEDERAL CORRECTIONAL COMPLEX`. Because the BOP only reports population data for RRCs in aggregate, all RRCs are included in `ALL BOP RESIDENTIAL REENTRY CENTERS`. Note that we still collect data at the most granular level reported, so non-aggregated data is available upon request. 