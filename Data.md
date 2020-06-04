## Data
### Sources
1. The Chronicle of Higher Education [Link](https://www.chronicle.com/article/Here-s-a-List-of-Colleges-/248626?fbclid=IwAR3dZE0hnOpLw_NcVF2Vm0E9zKcp5WyamXeiq2rJoZwaS_iiW45UCT28aMo)

We used this crowd-sourced compendium of colleges’ names and plans, used the links of the colleges’ statements to scrape the texts, which we used later for sentiment analysis. The version we used was last updated on May 28, although updates have since been made to the official dataset.

2. COVID-19 Cases and Death Data by County & by State [Link](https://github.com/nytimes/covid-19-data)

This data was obtained from the New York Times through Github. We use the data that the NYT uses for their reports, shared on GitHub, which has county and state level data updated daily. We mainly focus on the confirmed cases and confirmed deaths.

3. Specific Institutional Characteristics from 2018-2019 [Link](https://nces.ed.gov/ipeds/datacenter/DataFiles.aspx?goToReportId=7)

This data was obtained from the Integrated Postsecondary Education Data System. We downloaded all the datasets and merged them to a dataset of more than 340 variables describing different statistics and characteristics of the school such as endowment, assets, liabilities, enrolment, housing, number and average salaries of staff, etc.

### Merging the Data

***


## Picking Significant Variables
### Key Variables
- Distcrs: Whether remote courses are offered (Dummy variable)
- Applications: Number of applications per year
- Endowment: School endowment in dollars
- alloncam: Whether all students are required to stay on campus (Dummy variable)
- board: Whether room and board is provided (Categorical variable)
- number_locations: number of locations students are from (out-of-state and international)
- county: number of COVID-19 cases in the county
- saeq9at: average salary for instructional staff (specifically for associate professors) equated to a 9-month contract total
- sanin: salary outlays for full-time staff
  - sanin04: archivsts, curators, librarians/library technicians and people in academic affairs and other educational services
  - sanin05: management positions
  - sanin08: community, social services, legal, arts, design, entertainment, sports and media