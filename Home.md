Welcome to the presence-detector wiki!
# Architecture
Here's the proposed architecture
![](https://github.com/waldo121/presence-detector/blob/wiki/docs/Architecture.jpeg)
The raspberry pi periodically processes the data received from the sensors and communicates with the API via wifi through POST calls. The clients(i.e. RocketChat, websites, etc.) send GET requests to the API.
## Sensors
Ideas for the sensors: 
* Light sensor 
* Thermal sensor (allows to count number of person)
https://learn.adafruit.com/adafruit-amg8833-8x8-thermal-camera-sensor/raspberry-pi-thermal-camera
## Processing
If a Thermal sensor is used, image processing with opencv or similar library could be done to extract interesting region(regions where there are people) based on temperature and count the number of person.