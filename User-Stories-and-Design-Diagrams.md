# User Stories

* As a user, I want to see the amount of rainfall on campus today/this month/this year.
* As a user, I want to access the information from my phone and my computer.
* As a UC construction manager, I want to keep track of the rate that campus buildings are eroding due to rainfall.
* As a student at UC, I want to know when it is raining specifically on UC campus.

# Design Diagrams

## Level 0 - (Data flow from rainfall to Construction Manager)

![](https://raw.githubusercontent.com/prat97/CS-Senior-Design/master/Design_Diagrams/Diagram1.png)

## Level 1 - (Data flow from rainfall to UC Students)

![](https://raw.githubusercontent.com/prat97/CS-Senior-Design/master/Design_Diagrams/Diagram2.png)

## Level 2 - (Data flow from rainfall to UC Professors to Students)

![](https://raw.githubusercontent.com/prat97/CS-Senior-Design/master/Design_Diagrams/Diagram3.png)

# Description of Design Diagrams

The rainfall is collected in the graduated cylinder which is measured using an ultrasonic sensor. This data is then sent over to the arduino board which is then sent to the wifi-module to be analyzed by our backend and sent over to the host devices in presentable fashion. The host devices are used by the user to view all this data.