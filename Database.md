* Table: locations
  * id - smallint, index
  * lat - float, latitude of the location
  * lon - float, longitude of the location
* Table: esm
  * id - int, index
  * panelOutput - float, the panel output in watts/m<sup>2</sup>
  * shingleOutput - float, the shingle output in watts/m<sup>2</sup>
  * timestamp - timestamp, the time of the data point
  * location - smallint, references locations table to match to a location
  * heading - smallint, the heading of the trailer
  * panelAngle - tinyint, the angle of the panels

The locations table is linked as a foreign key to the esm table. That way, the link between location and datapoint is easily maintained.
Data is not automatically cleaned up, and after deployment for a sufficient amount of time, space constraints may require the data to be cleaned out from earlier years by using a conditional DROP statement.