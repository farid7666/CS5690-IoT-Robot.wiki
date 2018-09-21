# Node-Red II  
 
## General Objective:  
Begin to use node-red in more use-cases. Specifically, after some "demos", connect to the SensorTag and display data on the node-red dashboard for all of the data given by the sensor.  

## Requirements:  
* node-red
* all relevant nodes
* SensorTag

# Part 1 - Demos  

## Part Objective:  
Become more familiar with the different nodes in the default "library" of nodes that come with node-red. We do this by doing "demos" with each of the nodes we want to learn that shows a simple use case of that node.  
  
Pictures of all of the flows for the nodes are provided.  

***
## Demos  
### Random Number  
![](https://image.ibb.co/hAiA7K/random.png)  
***

### Change  
![](https://image.ibb.co/jXYcnK/setmessage.png)
***
### Range  
![](https://image.ibb.co/cJ8ouz/range.png)
***
### RBE
![](https://image.ibb.co/dh3z1e/rbe.png)
***
### HTTP
![](https://image.ibb.co/b8vq7K/http.png)

# Part 2 - (TI) SensorTag  
## Part Objective:  
Read data from the sensor tag and use a SensorTag node as input, sending the data to different outputs.  

## Notes:  
I, along with every other student who was using Windows in the class, was unable to complete the SensorTag portion, as the SensorTag node never connected with the SensorTag that I was given even though I was able to connect the SensorTag to my computer via Bluetooth.  
  
We know that getting the SensorTag node to work correctly on Windows requires a successful install of noble, a package which apparently allows the node to see connected Bluetooth devices. However, I was unable to install this package and classtime ran-out shortly after I had installed some of the dependencies.