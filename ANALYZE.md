## TOOLS BEING USED
- Due to the large number of rows (+5 million), SQL was used to aggregate the data.
The aggregated data was copied into spreadsheets. The data will be further manipulated in Google Sheets.
- RStudio Cloud was used to generate the line charts separated by day of the week (tidyverse packages)
- The heatmaps have been generated with python Pandas, GeoPandas, Folium.

## WHAT DATA TELLS
### A summary of what was done
1) Data was aggregated by type of user showing the number of rides for both casual and member riders.
- The number of rides is higher for members
- The number of rides starts increasing in March and decreasing in August. Summer must be a factor here.
- The number of casual rides is higher than member rides during the warmer months.
- The number of casual rides is higher during the weekend and the member rides are higher during the week.
- Member riders use the service mostly in the morning or late afternoon (commute to work), while casual rides prefer the service late afternoon. This behavior is especially true during the weekdays.
- During the weekends, the behavior is similar for both casual and member riders: there is a peak of uses in the afternoon.

2) Data was aggregated by average time of ride for both casual and member riders:
- Casual riders spend more time in average for each ride (~31 min). Member riders spend on average ~13min per ride.
- While the average ride duration is stable through the year for the members, the casual riders have longer rides during the warmer months.
- The same is true for the average ride duration during the weekends. It is up to 10min longer for casual riders during the weekends. For member riders, the duration is almost the same throughout the week.
- The average duration of the rides for casual riders is higher than member riders during the whole day.
- Casual riders rides tend to be very long on average between midnight and 4am. But the number of riders is the smallest during this period.

3) Data was aggregated by total time of rides (in hours) for both casual and member riders:
- Casual riders spent 2x more time in bike rides than the members.
- The total number of hours spent in bike peaks in June and July for casual riders.
- During the weekend, the bike usage is 3x higher for casual riders.
- The total duration of the rides is actually bigger at in the morning for member riders, but it is much higher after that for casual riders.
However, the difference is not much bigger during the weekdays, but casual riders use the bikes more during the weekends.

4) Busiest days and busiest stations have been found:
- The 20 busiest days for casual riders are during the weekends; for member riders, the days with the largest number of users are mostly during the week.
- The station in the shore area and the parks areas are the most used by the casual riders. The most used stations by the members are in the university area.

## Data and Codes
The codes used to retrieve data from the tables, the .RMD file from RStudio, the spreadsheet and the notebook (with the heatmaps) are in this GitHub.
