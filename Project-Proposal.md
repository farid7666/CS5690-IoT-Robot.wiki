# IoT Smart Car Monitoring System

## Idea:  
We want to create a mobile app that interacts with a [OBD connector](https://www.makeuseof.com/tag/obd-ii-port-used/) (either through Wi-fi or Bluetooth) in a car to get certain information about the car such as MPG, speed... essentially everything on the car dashboard.  

## Goal:  
Using this information we want to make suggestions on gas stations depending on your current location when the car fuel level is below a certain point. (Sending a notification SMS or push notification)  

We think this will help anyone that is going to be taking a long road trip manage their fuel consumption.  

## What we need to do to succeed:  
* Access the ODB-II port (We have a couple devices in mind)  
* Collecting data from the ODB-II port
* Sending data to the app (Android most likely)
* Analyze data
* Interact with Google Maps API to suggest gas stations