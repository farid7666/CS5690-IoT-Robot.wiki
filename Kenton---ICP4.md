# Node-Red  

![](https://image.ibb.co/bSCgEp/Flow.png)

_A picture of the flow created for the last part of the project_  

## General Objective:  
Create a simple flow using Node-Red that sends weather data in a tweet or to an email.  
## General Requirements:
* node.js
* node-red  
* node-red-node-openweathermap node

***

## Part 1 - Tweet:  

### Part Objective:  
Use the openweathermap node to get weather data for Kansas city. Send a this data in a tweet through the tweet node found in the node-red-node-twitter node.

### Requirements:  
* node-red-node-twitter node

### Notes:  
Having the twitter API keys prepared before-hand is pretty much necessary because you have to apply as a "twitter developer" to generate any keys.  

### Output:  

![](https://image.ibb.co/dZitS9/Tweet.png)

***

## Part 2 - Email:  

### Part Objective:   
Take the same data from part one, but now send it through an email.

### Requirements:  
* node-red-node-mail node

### Notes:  
Getting this to work was fairly involved.  
Eventually, what we found that worked was enabling two factor authentication on the google email we were trying to use, using port 465 and enabling secure connection allowed us to finally send an email.   

### Output:  
![](https://image.ibb.co/nJUTup/Gmail.png)


***
# Links to other wiki-pages:  
[Farid](https://github.com/farid7666/CS5690-IoT-Robot/wiki/ICP-4-(Introduction-to-Node-Red)-Farid)  
[Mihir](https://github.com/mihirpitale/icp-files-new/wiki)  
[Zarin](https://github.com/farid7666/CS5690-IoT-Robot/wiki/ICP4_Node_red_Zarin)