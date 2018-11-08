## Architecture Diagram of Map Status Update Subsystem
![](https://raw.githubusercontent.com/bubibubing/Lucky_Monster/master/AnalysisModel/architecture(map).JPG)

## System Interface Design

### Client - Call Centre Server

The client communicates with Call Centre Server through HTTP to fetch the crisis information.The client requires following interface:

Name: Fetch list of crisis  
Method: GET  
Expected response: a JSON string which contains crisis id, name, location, time and a brief summary  
Description: The server requires this information to provide user with an overview of what is happening across Singapore.

Name: Fetch crisis type  
Method: GET  
Expected response: a JSON string which contains crisis type id and the type name  
Description: To be displayed on the detail page of a crisis and enable filtering of crises  

### Client - External API

Besides the crisis-related information, the client needs also weather, PSI, road condition and other information to assist decision making. The information is fetched from external API through HTTP. Documentations of these APIs are available at:  
https://data.gov.sg/developer
https://www.mytransport.sg/content/mytransport/home/dataMall/dynamic-data.html
https://leafletjs.com/reference-1.3.4.html

The base map is provided by openStreetMap, a free map service available on the Internet. List of base map options are available at:  
https://leaflet-extras.github.io/leaflet-providers/preview/


= Test


import @angular
import @asymmetrik/ngx-leaflet
import leaflet
import rxjs
import zone.js/dist/zone
import zone.js/dist/zone-testing
import ./app.component
import ./app-routing.module
import ./app/app.module
import ./crisis-detail/crisis-detail.component
import ./crisis-layer/crisis-layer.component
import ./crisis-list/crisis-list.component
import ./custom-maker
import ./data
import ./data.service
import ./environments/environment
import ./map/custom-marker
import ./map/map.component

function getCrisisType():
	'''
This function checks gets CrisisType data from an API.

	Args:
        	nothing

    	Returns:
array of CrisisType objects
	''

function getCrisis():
	'''
This function gets Crisis data from an API.

	Args:
        	nothing

    	Returns:
array of Crisis objects
	''

function getCrisisAndType():
	'''
This function uses Promise to carry out getCrisisType() and getCrisis() from the respective APIs at the same time.

	Args:
        	Nothing

    	Returns:
Array of Crisis Types
Array of Crisis Events
	''

function getTemperature():
	'''
This function gets Raw Temperature data from an API.

	Args:
        	Nothing

    	Returns:
RawWeather object
	''

function getRawShelter():
	'''
This function gets Raw Shelter data from an API.

	Args:
        	Nothing

    	Returns:
RawShelter object
	''

function getPsi():
	'''
This function gets Raw PSI data from an API.

	Args:
        	Nothing

    	Returns:
RawPsi object
	''

function parseCrisisAndType(type, crisis):
	'''
This function takes the array arguments, processes the data such that each Crisis corresponds to its respective CrisisType, finds the latitude and longitude for each Crisis location and then adds the Crisis objects (containing all the other Crisis information as well such as name and description) into an array to be returned.

	Args:
        	type (array of CrisisType): The types of crisis in the system
	crisis (array of Crisis): All the crisis in the system

    	Returns:
array of Crisis objects
	''

function parseRawWeather(raw):
	'''
This function takes the RawTemp object argument, processes the data such that each Temperature object contains the location of the station and also the temperature reading and then adds the Temperature objects into an array to be returned.

	Args:
        	raw (RawWeather object): All of the weather data taken from the API

    	Returns:
array of Weather objects
	''

function parseRawShelter(raw):
	'''
This function takes the RawShelter object argument, processes the data to find the latitude and longitude for each Shelter location and then adds the Shelter objects (containing all the other Shelter information as well such as name and description) into an array to be returned.

	Args:
        	raw (RawShelter object): All of the shelter data taken from the API

    	Returns:
array of Shelter objects
	''

function parseRawPsi(raw):
	'''
This function takes the RawShelter object argument, processes the data such that each Psi object contains the location and reading of the psi and then adds the Psi objects into an array to be returned.

	Args:
        	raw (RawPsi object): All of the PSI data taken from the API

    	Returns:
array of Psi objects
	''

function receiveListSelect(selected):
	'''
When a Crisis in the crisis list is selected, this function changes the map zoom to 15 and changes the center of the map to the location of the crisis.

	Args:
        	selected (Crisis object): The selected crisis from the crisis list

    	Returns:
nothing
	''

function receiveMapSelect(selected):
	'''
When a Crisis in the crisis list is selected and the map's zoom is less than 15, this function changes the map zoom to 15 and changes the center of the map to the location of the crisis.

	Args:
        	selected (Crisis object): The selected crisis from the crisis list

    	Returns:
nothing
	''

function  getCrises():
	'''
This function makes use of the getCrisisAndType() function, parses the variables returned into the parseCrisisAndType(type, crisis) function and adds each of the Crisis object into an array of Crisis objects named “crises” . Afterwards, the initCrisisLayers() function is called.

	Args:
        	Nothing

    	Returns:
nothing
	''

function  getTemps():
	'''
This function makes use of the getTemperature() function, parses the variable returned into the parseRawWeather(raw) function and adds each of the Weather object into an array of Weather objects named “temps” . Afterwards, the initTempLayer() function is called.

	Args:
        	Nothing

    	Returns:
nothing
	''

function  getShelters():
	'''
This function makes use of the getRawShelter() function, parses the variable returned into the parseRawShelter(raw) function and adds each of the Shelter object into an array of Shelter objects named “shelters” . Afterwards, the initShelterLayer() function is called.

	Args:
        	Nothing

    	Returns:
nothing
	''

function  getPsi():
	'''
This function makes use of the getPsi() function, parses the variable returned into the parseRawPsi(raw) function and adds each of the Psi object into an array of Psi objects named “psis” . Afterwards, initPsiLayer() function is called.

	Args:
        	Nothing

    	Returns:
nothing
	''

function  getUserLocation():
	'''
This function grabs the user’s current location and the position is parsed into the initUserLocation(position) function to carry out the function.

	Args:
        	Nothing

    	Returns:
nothing
	''

function initCrisisLayers():
	'''
For each Crisis object in the crisis array, this function creates a marker with the icon for the crisis type of the crisis and place it onto the map based on the location of the crisis and bind a popup to the crisis with the description of the crisis. Each of the markers are then pushed into an array of custom markers named after their crisis type, for example "fireMarkers".

	Args:
        	nothing

    	Returns:
nothing
	''

function initTempLayer():
	'''
For each Temperature object in the temp array, this function creates a marker with the reading of the temperature as text in replace of an icon and place it onto the map based on the location of the temperature. Each of the markers are then pushed into an array of markers named "tempMarkers".

	Args:
        	nothing

    	Returns:
nothing
	''

function initShelterLayer():
	'''
For each Shelter object in the shelter array, this function creates a marker with the shelter icon and place it onto the map based on the location of the shelter and bind a popup to the shelter with the shelter name, description and a link directing to the shelter. Each of the markers are then pushed into an array of markers named "shelterMarkers".

	Args:
        	nothing

    	Returns:
nothing
	''

function initPsiLayer():
	'''
For each Psi object in the psi array, this function creates a marker with the reading of the psi as text in replace of an icon and place it onto the map based on the location of the psi. Each of the markers are then pushed into an array of markers named "psiMarkers".

	Args:
        	nothing

    	Returns:
nothing
	''

function initUserLocation(position):
	'''
This function takes the position argument, creates a marker with the user icon and places it onto the map based on the position’s location and binds a popup with the text “Your Current Location”.

	Args:
        	position (Position object): The user’s current location

    	Returns:
nothing
	''

function onClickMarker(marker):
	'''
When a marker is clicked on, this function opens the popup bound to the marker.

	Args:
        	marker (CustomMarker object): The marker selected on

    	Returns:
nothing
	''

function onClickCheckbox1(index):
	'''
Depending on the checkbox selected, which corresponds to a type of crisis, this function displays only the crisis with the selected crisis type on the map and crisis list.

	Args:
        	index (number): The index of the checkbox selected

    	Returns:
nothing
	''

function onClickCheckbox2(index):
	'''
Depending on the checkbox selected, which corresponds to the other 3 types of data (temperature, shelter, psi), this function displays only the selected type of data on the map.

	Args:
        	index (number): The index of the checkbox selected

    	Returns:
nothing
	''
