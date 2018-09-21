# Part 1-
## objective 
create a random number and by using switch node to generate the output with debug switches showing greater than, equal to or less than a certain value which is fixed.
Requirements- timestamp node, random number generator function, switch node and three debug message node along with one payload message node.
## Description 
1) Firstly,connect all the nodes according to the flow chart.
2) Following, make sure to write the java script in the random number generator function to generate the random number required.
Additionally, connect the function to switch node, in which configure your parameters for less than, greater than or equal to values, thereby will forward the values to the connected debug options following in respective category.
-------------------------------------------------------------------------------------------------------------------------
# Part-2
## objective
 generate a hello world message by using the change node
requirements- change node, timestamp node and debug node.
## Description
1) connect the timestamp node and change the timestamp node to string mode and input your string.
2) Then, it changes to string value and inputs the data from change node mentioned to the output and it displays the desired string you wish to get it display.
--------------------------------------------------------------------------------------------------------------------------
# Part-3
## Objective
 Generate the payload and built an output in  the 0-5 range depending on the parameters fixed in your payload description.
Requirements- range node, payload type-numbers node and debug node
## Description
1) connect the payload inject to number type and put your desired values in the inject node.
2) following, connect the range node to the inject nodes where the input range is set and the output range is set.
inject the values and the output would be in the range from o-5, in my case i set 128, 512 and 667 and had the desired output in range from 0-5.
--------------------------------------------------------------------------------------------------------------------------
# Part 4
## Objective
read by execution node usage to block certain values in the output channel 
requirements- rbe node, function generator, inject node and a debug node.
## Description
1) Connect the function random generator to the narrow-band which has parameter set to less than or equal to 50 in my case.
2) restricts value above 50 in the output section.
-------------------------------------------------------------------------------------------------------------------------
# Part-5
## Objective
generate a website with an html page hosted in node-red
Requirements- http get node, http output node and template node which contains the html file.
## Description 
1) connect the http socket with get mode with the url mentioned as your wish.
2) edit the template with an html we page design in order to get it in the web page.
3) get the output at the url http://127.0.0.1:1880/hello-headers

by- Mihir Pitale
--------------------------------------------------------------------------------------------------------------------------
Issues faced with the use case-
not able to install sensor-tag and collaborate it with the local host. 
![](https://ibb.co/mWatBe)
![](https://ibb.co/cMCvPz)
![](https://ibb.co/ccD24z)
![](https://ibb.co/f6PQPz)
![](https://ibb.co/c20bWe)
![](https://ibb.co/jbH1xK)
![](https://ibb.co/gZbuHK)
![](https://ibb.co/iOAzjz)
![](https://ibb.co/iQUs4z)
![](https://ibb.co/gOokPz)