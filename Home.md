Assuming that the last GPS location is available (for example, before entering a tunnel), the successive location can be iterated and projected to an offline map using only a Magnetometer and Hall sensor. The magnetometer will be used to determine the orientation\direction of the ego vehicle and the Hall sensor can be used to calculate the distance traveled. 
Now in order to impose the distance and angle information, Latitude and Longitude information are difficult to use, so I have used the UTM coordinate. This is helpful as the distance I am getting in real time can be imposed and projected to the map to know the exact location of the ego vehicle.
The sensor reading is first converted to UTM distance, then the GPS coordinates are updated based on the UTM distance. 


In order to augment the data and improve accuracy, the available GSM signal coming from the nearest mobile tower or free Wi-Fi can be used (whenever available) to fuse the reading using a Kalman filter to even improve the accuracy of the sensor readings.


![image](https://user-images.githubusercontent.com/101677626/210285631-bc1dfab4-1f26-4be8-ac1e-fb88aebfce76.png)
