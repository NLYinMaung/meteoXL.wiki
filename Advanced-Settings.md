# The Prescence
Advanced features are hidden because they were not deemed to be included in the normal UI.

## 1.List of Abbreviations
A list containing explanation of abbreviations of weather information variables such as temp=temperature etc. with their measurement units were provided.\
This list also contains different aspects in 1 interface changeable via doubleclicking the header to save precious UI space.\
It contains, explanation of hourly data variablenames, those of daily data and the weather condition code (coco).

## 2.References
This list has all the REST API and non-API sites used in this tool.\
It was meant to help those who wants to create their own similar projects.

## 3.Developer Options
Currently 3 options can be turned on with this button.
<ol>
    <li>WeatherInfo Server replies</li>
    <li>Weather Station info Server replies</li>
    <li>The constructed URL (sans API Key as Header field) that can be copied and checked via tools like Postman.</li>
</ol>

## 4.Different buttons to deal with the expanding section of Advanced Settings.
  - Pause AutoResize Countdown - to pause the timer to re-hide the Advanced section (the timer will re-continue)
  - Shrink - to immediately re-hide the Advanced section (the timer will be cancelled)
  - Keep Expanded - to keep the Advanced section expanded (the timer will be cancelled)

## 5.Free Date Selection
Releasing the limits of selecting any date before Today is not a good idea as it might come into conflict with the meteostat endpoints' daily&hourly data retrieval.\
Therefore, inside the date selection code, some limitations were set to follow meteostat's requirements for example, not allowing the selection of the start date beyond 369 days from the pre-selected end date etc.\
However, it was expected that there will be such requirements as retrieving historical weather data well beyond 369 days from today.\
This could be achieved by moving the end date first to the day after the start date but this seems quite hectic even by thinking about it if the required duration is several years in the past.\
This button was made for such scenario in mind where the start date can be freely move past 369 days from the end date.\
However, the freely selected duration shall be checked again before the getWeather button can be pressed whether it is within the required guidelines based on if hourly or daily daily frequency was selected.\
And data retrieval shall not be allowed until a correction on the duration was made.

## 6.API Key Button
The last but perhaps the most important button.\
This button will show/hide the API Key button in normal interface.\
This API Key button will allow the user to view/edit the meteostat API Key.