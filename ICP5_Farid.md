# Node-red
## Part - 1 : Switch Case
### Objective : Create a random number, use three case and use switch node to show in the debug window based on the condition.
### Requirement: 
1. node-red
2. nodes: inject-node, function-node, debug-node, switch-node
### Description: 
1. Connect all the required node according to picture.
2. Introduce 3 case inside the switch node, less than 50, equals to 50 and more than 50.
3. Change the names of the debug windows connected with switch-node.
4. After deploy, inject the timestamp and it will show the random value in the debug window in specific debug node according to the condition. 
![](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5/switch-node.PNG)
![](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5/switch-node-output.PNG) 
## Part - 2 : Change Case
### Objective : Use change node to change the string value of timestamp and show it in the debug window based on the condition.
### Requirement: 
1. node-red
2. nodes: inject-node, debug-node, change-node
### Description: 
1. Connect all the required node according to picture.
2. Use the "CHANGE" option in the change node to replace world "hello" with "node-red".
3. After deploy, inject the timestamp and it will show the changed string in the debug window.
![](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5/change_node.PNG)
![](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5/change-node-output.PNG)
## Part - 3 : rde (Report by exception) Case
### Objective : Create a random number, use rde node to show the value in the debug window if the value from the function node is changed by 10%.
### Requirement: 
1. node-red
2. nodes: inject-node, function-node, debug-node, rde-node
### Description: 
1. Connect all the required node according to picture.
2. Set the condition in rde-node.
4. After deploy, inject the timestamp and it will show the random value in the debug window the condition met.
![](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5/rde-node.PNG)
![](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5/rde-node-output.PNG)
## Part - 4 : range case
### Objective : Use three numbers to show how to use range-node
### Requirement: 
1. node-red
2. nodes: inject-node, function-node, debug-node, range-node
### Description: 
1. Connect all the required node according to picture.
2. Configure the range-node.
3. After deploy, it will show on the debug window for it injection.
![](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5/range-node.PNG)
![](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5/range_node-output.PNG)
## Part - 5 : html case
### Objective : Create and show a web page with html-node.
### Requirement: 
1. node-red
2. nodes: inject-node, function-node, debug-node, html-node
### Description: 
1. Connect all the required node according to picture.
2. Write down the html page in appropriate function node
3. After deploy, we can access the web page on mentioned URL in the html-node
![](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5/html-node.PNG)
![](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP5/html_page.PNG)

# ISSUE
1. We were trying to connect the sensor tag with windows via Bluetooth but we didn't able to.
2. We followed the instruction in this link [link](https://github.com/noble/noble#prerequisites)
3. After installing Zadig it disabled laptop Bluetooth.
