
#  Objective: 
To understand the working principle of different nodes in node-red and also connect sensor with own PC and visualize all the sensor related info on NodeRED dashboard 

##  Problem 1: 
Create a Random Number Generator and visualize the Numbers depending on number value.

![Problem 1](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/Random_Number_problem.PNG)

Methods:
* We draw then flow as per instruction.
* Then create a function in java script which generated a random number and gives the output.
* Depending on the number range, different switch case is initialized.
* For a number less than 50, "Switch case 1" is enabled.
* For a number equal to 50, "Switch case 2" is enabled.
* If the number is greater than 50, "Switch case 3" is enabled.

![Output for random number generator](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/Random_Number_output.PNG)

## Problem 2:

Use of change node in your flow.

![change node problem](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/change_node_problem.PNG)

### Methods:
* Input is "Hello".
* Which is changed to "Bye" by the "change" command.
* The change command searches for a given input and changes the input according to specification.

![change_node_output](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/change_node_output.PNG)

##  Problem 3:

Use of Range in flow.

![Range problem](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/range_problem.PNG)

### Methods:

* Range node is used to give the input range and output range.

![range output](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/range_output.PNG)

## Problem 4:
Use of Report by Exception (rbe)

![rbe_problem](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/rbe_problem.PNG)

### Method:
* A random number generator was used.
* The number was passed through an "rbe" node.
* The condition was set as "if the new number is lesser that 50% of previous number, it will be blocked".

![rbe output](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/rbe_output.PNG)

##  Problem 5:

Creating an html page 

![html_problem](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/html.PNG)

### Method:
* Flow was created according to the above mentioned figure.
* Appropriate code was given to the template (introduction page) node. 
* Required body and header tag was given in the code.
* Upon insertion, a html page was created.

![html_output](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/html_output.PNG)

# ICP:

##  Problem:
Connecting NodeRED with sensortag  and visualizing the data

### Method:

* At first we downloaded the node for sensor tag.
* Then all the charts and functions are added according to the requirement.
* Some problems were faced during the connection of the device with the bluetooth. The problem was due to the version of PC. To solve this, I downloaded a latest versionof bluetooth device.
* Few commands were run as administrator:
          npm install --global --production windows-build-tools
          npm install noble
* We installed a tool named "Zadig" as per instruction in "https://github.com/noble/noble#prerequisites"
* The installation of the tool removed the bluetooth icon from my PC.
* To solve this problem, bluetooth driver was again installed.
* Upon reloading the "node-red" page, the sensortag icon gets removed. For that I tried to uninstall the node and reinstall it. This solved the problem.

[LInk for all files for ICP5](https://github.com/farid7666/CS5690-IoT-Robot/tree/master/ICP5_Zarin)

