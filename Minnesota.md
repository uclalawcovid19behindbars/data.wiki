## Known Issues

Facilities including MOOSE LAKE, LINO LAKES, and WILLOW RIVER have major instances of falling cumulative counts in COVID-19 cases among the incarcerated population in the historical COVID-19 data from March 2020 through November 2020. 

**April 2022:** From April 7 to April 11, the number of vaccinations given to incarcerated people fell by 3,890. The state DOC says this is an issue of archived data that is it working to fix. Not fixed as of May 2, 2022. Explanation from Director of Communications and Community Engagement Nick Kimball below:

> Here’s the crux of what happened: there are two vaccine tables on the dashboard that give different data points about the incarcerated population. The table where you noted the big drop was originally created to show the total cumulative doses administered to incarcerated men and women from the beginning of the vaccine process – whether the person who received the dose is still incarcerated or not. The other table, which is just below the cumulative table and is titled “Vaccine Data for Currently Incarcerated Population,” focuses on people (rather than doses) and shows vaccination status data only for people who are currently incarcerated. So that table is quite dynamic and fluctuates as people are released and new people come in.
 
> I learned today that the underlying Smartsheet that populates the cumulative table hit capacity on or around April 11 – they couldn’t add any more data to it. So the data team solved the issue by archiving the data for essentially all the people who are no longer incarcerated so they could continue to track new doses going forward. But that caused the decrease you saw on the cumulative table.

## Data Updates

Started collecting vaccination data in Spring 2021 and updating the data as the state adds more detailed variables to [their dashboard](https://mn.gov/doc/about/covid-19-updates/). The current vaccination variables are defined as: 

* Residents.Initiated = `Client Received 1st Dose` + `Client Received J&J Vaccine`, 
* Residents.Completed = `Client Received 2nd Dose` + `Client Received J&J Vaccine`, 
* Residents.Vadmin = `Client Received 1st Dose` + `Client Received 2nd Dose` + `Client Received J&J Vaccine`
* Staff.Initiated = `Staff Received 1st Dose Only` + `Staff Started External Vaccination Process` + `Staff Completed DOC Vaccine Process` + `Staff Completed External Vaccination Process`, 
* Staff.Completed = `Staff Completed DOC Vaccine Process` + `Staff Completed External Vaccination Process`, 
