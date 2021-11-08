# Overview

We decided to implement a smart home system using BLE in this project. The system is focused on helping with car parking in a home garage and turning on light automatically when it senses someone is inside the house and all the information will be collected by the central hub display. 
This design comprises two servers and one client. Their functionality can be broken down based on the following description: 

[Server 1] 
This server will be placed in the garage and act as a car park helper. It uses a distance sensor to detect whether a car is in position. When it detects a car is around, it will start to measure the car distance and the buzzer will be turned on and warn the driver if the car is too close to the wall

[Server 2]
This server will also be placed inside the garage to control the light if the sensor detects the driver is off the car and the ambient light is low. This server will require one IR break beam to detect object motion and a light sensor to detect the ambient brightness. If the light state is changed, the server will send an indication to the client and the client will display the light state information in the central hub.
 
[Client]
The client acts as a central hub and is placed inside the house. Other than collecting information from both servers and displaying the states of two servers, it also measures both the temperature and humidity of the house and then displays them on the screen. 

Each one of us will be responsible for one board at the early stage of the project and then integrate everything together when all sub-modules are done. 
 
# Project Members
Fanghao Han \
[Jiabin Lin : Server 2](https://github.com/JiabinLin12/IoT_Smart_Light_Server) \
Sona Subair 

# Schedule Page
[Schedule Page](https://github.com/JiabinLin12/IoT_Smart_Light_Server/wiki/Project-Schedule-Wiki-Page)
