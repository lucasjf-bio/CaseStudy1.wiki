## DATA SOURCES
The data can be accessed in the [link](https://divvy-tripdata.s3.amazonaws.com/index.html).
The data is used under this [license](https://ride.divvybikes.com/data-license-agreement).
It represents 12 months of bike usage: from 04/2021 to 03/2022. Each month is contained in a .csv file.
The source is reliable because it was collected by the own company. It is comprehensive because it comprises all stations for that period.

## FILE LOCATION
Files have been uploaded to the BigQuery under the project "casestudy1".

## DESCRIPTION OF COLUMNS
- ride_id STRING : id for the ride (or trip)
- rideable_type STRING : equipment used for the ride (e.g. electric bike)
- started_at TIMESTAMP : start time
- ended_at TIMESTAMP : end time
- start_station_name STRING : start station name
- start_station_id STRING : start station id
- end_station_name STRING : end station name
- end_station_id STRING : end station id
- start_lat FLOAT : latitude of start station
- start_lng FLOAT : longitude of start station
- end_lat FLOAT : latitude of start station
- end_lng FLOAT : longitude of start station
- member_casual	STRING : annual member or casual rider

### WORKING WITH THE DATA
A code combining all the data together with UNION ALL was developed and saved to the main page
