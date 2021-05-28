# Basics behind meteoXL
<img src="https://github.com/NLYinMaung/meteoXL/blob/main/images/meteoXL%20on%202021-05-28_11-33-38%20masked%20and%20cropped.png" width="90%" height="90%"/><br>

## The Code
**meteoXL** works behind a userform by employing REST API Calls to meteostat API endpoints using **WinHttpRequest** and **MSXML2**.\
Since meteostat returns data in a JSON format and MS Excel 2010 VBA (the development environment for this tool) has no JSON support, this [JSON Parser](https://medium.com/swlh/excel-vba-parse-json-easily-c2213f4d8e7a) module was used.\
The parts of the code where xml data was returned such as some geolocation API calls, MSXML2 was used.

## External modules
The following modules were incorporated into this tool (with some degrees of code adjustments)
  - [NIC to IP address](https://myengineeringworld.net/2014/12/public-ip-mac-address-vba.html)
  - [JSON Parser](https://medium.com/swlh/excel-vba-parse-json-easily-c2213f4d8e7a)
  - [load-url-image onto userform](https://www.mrexcel.com/board/threads/load-url-image-into-userform.1060189)


## The flow
### 1. NIC to Internal & External/Public IP
Initially, the External/Public IP address of the user's NIC was identified, using a combination of WMI and REST API call to **[dnsomatic](myip.dnsomatic.com)**.\
This NIC may or may not be the exact NIC associated with that External IP address but most of the times, it should.

### 2. IP to Country & IP to Lat/Lon
Then the country and the city were identified using another REST API call to [ipapi](ipapi.co).\
The same call also provides the Lat/Lon Geolocation of the External IP address.

### 3. Country Flag
The country code returned by [ipapi](ipapi.co) was used to fetch the country flag from [flagcdn](flagcdn.com).\
Please note that this is not a REST API Call but rather using a Windows API call, URLDownloadToFile to download the flag jpg file and the upload it into a userform image control.

### 4. IP to Altitude
[opentopodata](api.opentopodata.org) was used to get the altitude of the location pointed by the Lat/Lon from the above step.
### 5. IP to Street address
Another REST API call is made to [geocode.xyz](geocode.xyz) to get the Street Address of the External/Public IP address.\
This is by no means accurate but was undertaken to show that it is possible and in the future, the results were expected to become more accurate.

### 6. Nearby Weather Stations
The meteostat API provides infomation on a list of nearby(within a radius of 100km) weather stations.

### 7. Retrieving Weather Information
Using the Geolocation Lat/Lon information that's already in our hands, the hourly/daily weather information of that location was obtained from meteostat using the API Key.\
One thing to note here, is that, the point weather data seems calculated/interpolated based on a number of nearby weather stations.\
Therefore, for example, sometimes, (especially) the hourly weather data, that was returned, will have a today's full data before midnight is reached.\
However, upon using Weather Stations to retrieve data, it can be found to return with null data for the hours not yet reached.

### 8. A Weather Station's detailed information
A weather station's information such as it's location, country, various meteorological station IDs and the amount of data available can be found out by querying with the station's ID.

### 9. Exportation of the retrieved data to worksheet
The retrieved weather data can be previewed in the ListViews on the userform but further analysis and processing, these data can be exported to a selected cell/range on the worksheet as per user's desire.

### 10. References/Legends and Advanced Settings 
More advanced information and settings are hidden in order not to clutter the UI but they are actually existing in a place as close as double-clicking the userform client area (the parts of the userform not occupied by a userform control).