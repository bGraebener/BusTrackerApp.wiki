>### 1.1 What problems is the app trying to solve?

>>Bus stops in Ireland often lack information about what routes service this particular stop, timetables for the routes or information about when the next busses are due. Additionally, sometimes a bus stop itself is difficult to identify due to missing or badly visible signs.

>>The Bus Tracker App aims to aid the user with finding bus stops in close proximity to the users’ device, advise them of the routes serviced at the bus stop, inform about the next busses to arrive at the stop and when they are due.
The second feature of the app is to search for a bus stop by name. The app searches for bus stops whose names include the users search term. It then displays the same information about the bus stops found as for the proximity search.
Additionally, the user has the option of feeding the information about a stops' location to the devices navigator app and get directions to the stop.

>>The purpose of the app is to give the user an easy and quick way to retrieve information about where to find a bus stop that is close or in cases where the user knows the bus stop, bring up real time information about the next busses that are due to leave from the stop.

>>The app can help in situations where a user is unfamiliar with the area, e.g. on holidays, business trips or for tourists who are unfamiliar with public transport in the area.


>### 1.2 How does it solve it?

>>The App offers a choice to search for bus stops by name or by proximity in order to be able to navigate to the found bus stop and secondly to get information about routes and times of busses at the specific bus stop.

>>After choosing either of the two options to search for stops, the app retrieves the devices’ geolocation coordinates and fetches data about all bus stops in Ireland from a REST Web Services API. In the case of the proximity search, it calculates the distance of every stop to the users’ device, sorts the stops by order of ascending distance and displays either the 5, 10, 15 or 20 closest bus stops according to the users’ choice. 

>>If the user searched for a stop by search term, the app searches in the ‘fullname’ property of the bus stop data to find matches.

>>Once the calculations are finished, the app shows the user either the previously chosen amount of bus stops that are closest to the device or any number of stops that match the users search term. It provides a short overview of the stops with information on the bus stops id-number, its full name, routes that service that stop, and the distance to the device in kilometres.

>>The user then has the option to get the timetable for a specific bus stop or bring up the devices navigation app with the coordinates for the chosen bus stop.

>>The timetable page displays information about the bus stops’ name, id, the final destination for the route and the next five busses that are due to arrive at the bus stop.

>>The timetable page is refreshable by dragging the information card down. A message is displayed that the information about the busses is updating.

>>The user can bring up the devices navigation app with the coordinates for the chosen bus stop from the timetable page as well.
