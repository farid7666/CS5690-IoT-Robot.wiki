
#  Objective: 
To understand the working principle of different nodes in node-red and also connect sensor with own PC and visualize all the sensor related info on NodeRED dashboard 

##  Problem 1: 
Create a Random Number Generator and visualize the Numbers depending on number value.

![Problem 1](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/Random_Number_problem.PNG)

Methods:
* We draw then flow as per instruction.
* Then create a function in java script which generated a random number and gives the output.
* Depending on the number range, different switch case is initialized.

![Output for random number generator](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/Random_Number_output.PNG)

## Problem 2:

Use of change node in your flow.

![Change node problem](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/Random_Number_problem.PNG)

Methods:
* Input is "Hello".
* Which is changed to "Bye" by the "change" command.

![change_node_output](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/change_node_output.PNG)

##  Problem 3:

Use of Range in flow.

![Range problem](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/range_problem.PNG)

Methods:

* Range node is used to give the input range and output range.

![range output](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/range_output.PNG)

## Problem 4:
Use of Report by Exception (rbe)

![rbe_problem](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/rbe_problem.PNG)

Method:
* A random number generator was used.
* The number was passed through an "rbe" node.
* The condition was set as "if the new number is lesser that 50% of previous number, it will be blocked".

![rbe output](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/rbe_output.PNG)

##  Problem 5:

Creating an html page 

![html_problem](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/html.PNG)

Method:
* Flow was created according to the above mentioned figure.
* Appropriate code was given to the template (introduction page) node. 
* Upon insertion, a html page was created.

![html_output](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5_Zarin/html_output.PNG)

# ICP:

##  Problem:
Connecting NodeRED with sensortag  and visualizing the data

