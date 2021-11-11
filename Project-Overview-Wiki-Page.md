# Overview

We decided to implement a smart garage system using BLE in this project. The system is focused on helping with car parking in a home garage and turning on light automatically when it senses someone is inside the garage and all the information will be collected by the central server in order to act on the corresponding sensor activities. 
This design comprises one server and one client. Their functionality can be break down based on following description: 

## [Server] 
This server will be placed in the garage and it has two main functionalities. 

First, a car park helper. It uses a distance sensor to detect whether a car is in position. When it detects a car is around, it will start to measure the car distance and sent information to the client indicating that the car is close 

Second, a smart light system. If the sensor detects the driver is off the car and the ambient light is low it will indicate to the client to turn on the light(LED). This functionality will require one IR break beam to detect object motion and a light sensor to detect the ambient brightness. If both conditions are satisfied, the server will send the indication to the client and the client will turn on the LED.  

## [Client]
Client acts as a central hub to collect indication information from the server, and turn on the light or buzzer based on the server state. Client monitors certain physical and chemical parameters temperature and equivalent Carbon dioxide level inside the garage and displays it  to users via LCD.Before the communication, the client also needs to issue the encryption link in order to communicate with the server.

 
# Project Members
Fanghao Han \
[Jiabin Lin : Server 2](https://github.com/JiabinLin12/IoT_Smart_Light_Server) \
Sona Subair 

# Schedule Page
[Schedule Page](https://github.com/JiabinLin12/IoT_Smart_Light_Server/wiki/Project-Schedule-Wiki-Page)
