## TOOLS BEING USED:
All the files have been uploaded to the BigQuery. SQL will be used to process the files
Due to the large size of files, the processing will be mostly done in BigQuery, but the reports will be downloaded to work in a spreadsheet as necessary.

## LOG OF CHANGES:
1) Find null cells (check COUNT_NULL code) 
![image](https://user-images.githubusercontent.com/103135626/162251711-679b3632-8458-4d79-b855-cb9211912339.png)
- There are many null cells on the columns start_station_name, start_station_id, end_station_name, end_station_id, but if necessary, the name can be found using the latitude/longitude provided.
- There are 4716 rows with no data for end station, those cells will not be counted towards the analysis (will be removed). This data represents 0.08% of total data.
- There are 145 rows where the started_at time is after ended_at time. A WHERE clause will be added to the analysis to consider only the data where the ended_at time is after the started_at time.
2) Check timestamp
- The length of all timestamp cells was checked and it is the same.
- The max/min dates have been checked and are inside the expected range of 04/2021 - 03/2022.
3) Latitude and longitude have been checked. There is only one cell that has the start lat/long in Montreal, but it looks like a test, so it can be removed from the cleaned dataset.
4) The exported dataset will ignore the name of stations because having the latitude and longitude is enough to plot in R.
