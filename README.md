## README.md for R Programming for Researchers: Homework 5

This is the final homework assignment of the semester and should help me get acquainted with use GitHub repositories. 
Thanks, Brooke, for your phenomenal instruction!

The purpose of this R project is to analyze homicide data from the city of Durham, North Carolina. 
This data was collected by the *Washington Post* and spans from 2007 through 2017.
The data I used for this analysis is a subset of their full data, which can be found in the `data` subdirectory or on their [GitHub repository](https://github.com/washingtonpost/data-homicides).
Filtered for Durham observations, the data set consists of 276 rows total.

Below is a table describing the columns in the data set used.

| Name | Description |
| - | - |
| `uid` | The ID number assigned to the case |
| `reported_date` | The date the homicide was reported, in the format `YYYYMMDD` |
| `victim_last` | The last name of the victim, can be `Unknown` |
| `victim_first` | The first name of the victim, can be `Unknown` |
| `victim_race` | The race of the victim, `Black`, `Hispanic`, `White`, or `Other` |
| `victim_age` | The age of the victim in years |
| `victim_sex` | The sex of the victim, `Male` or `Female` |
| `city` | The city where the homicide was reported, `Durham` |
| `state` | The state where the homicide was reported, `NC` |
| `lat` | The latitude of the site of the reported homicide, in decimal degrees |
| `lon` | The longitude of the site of the reported homicide, in decimal degrees |
| `disposition` | The current status of the case, including whether it is closed or open and, if it's closed, if a suspect was arrested |

In the R Markdown file `homework_5.Rmd`, I generate a map showing the locations of reported homicides in Durham, broken down by both race and ultimate outcome (`Solved` or `Unsolved`).
This map can be found in the `figures` subdirectory or on the `homework_5.pdf` PDF document. This PDF and the R Markdown file can both be found in the `writing` subdirectory.
I also calculate the solve rates for each race, but a test of proportions (not shown) did not indicate any differences among the groups.