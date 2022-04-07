## TOOLS BEING USED:
All the files have been uploaded to the BigQuery. SQL will be used to process the files
Due to the large size of files, the processing will be mostly done in BigQuery, but the reports will be downloaded to work in a spreadsheet as necessary.

## LOG OF CHANGES:
1) Find null cells (check COUNT_NULL code) 
![image](https://user-images.githubusercontent.com/103135626/162251711-679b3632-8458-4d79-b855-cb9211912339.png)
- There are many null cells on the columns start_station_name, start_station_id, end_station_name, end_station_id, but if necessary, the name can be found using the latitude/longitude provided.
- There are 4716 rows with no data for end station, those cells will not be counted towards the analysis (will be removed). This data represents 0.08% of total data.
