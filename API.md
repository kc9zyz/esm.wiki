# API

The API can be accessed with GET and POST requests to http://egr.gvsu.edu/~esm/data/

## List of Assets
The asset URL encoded parameter defines which operation to perform. The following assets are valid:
* **current-data** : Returns the latest data in an object containing:
    * **panelOutput** : Current panel output in W/m<sup>2</sup>
    * **shingleOutput** : Current shingle output in W/m<sup>2</sup>
    * **timestamp** : The latest timestamp reported by the module
* **historical-data** : Returns historical data, as an object containing: 
    * **times** : The list of times in the dataset
    * **panelOutputs** : The list of panel outputs in the dataset
    * **shingleOutputs** : The list of shingle outputs in the dataset
    * **headings** : The list of headings in the dataset.
    * **panelAngles** : the list of panel angles in the data set
    * **locations** : the list of locations in the dataset
* **locations** : Returns the list of all locations the module has been in an object, containing:
    * **locations** : List of all locations, [latitude, longitude]
    * **lastSeen** : List of last seen times for each location
    * **totalOutput** : Integrated output at each location over the course of deployment