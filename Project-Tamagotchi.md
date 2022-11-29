# Preview 

Our project was to create own virtual pet, in other words Tamagotchi by using TIDC-CC2650STK SensorTag. Tamagotchi located inside course backend server and our job was to communicate with that wireless and create all needed functionalities by using SensorTag. 

&nbsp;

<img src="https://www.ti.com/diagrams/tidc-cc2650stk-sensortag_1_main.gif" width="350" />
<img src="https://cdn.coolstuff.com/pub_images/original/18474_01.jpg?method=crop&type=auto&width=1200&height=630" width="350" />

&nbsp;

# Communication and SensorTag

### Communication with course backend was two options:

* Wireless by using ready-made course library.

* UART by using Node gateway. 

We implement both ways, but Wireless couldn't handle as many functions as we created.. So we used UART in our  final version.



### SensorTag functionalities:

Tamagotchi functions based mainly in data which is collected by SensorTag sensors. In project we use four sensors:

* TMP007: Temperature 

* OPT3001: Brightness

* BMP280: Air pressure

* MPU9250: Motion sensor 

And Three other SensorTag own functionality: 

* Buzzer 

* Battery 

* Buttons


# Basic idea behind Tamagotchi


![Image 29 11 2022 at 17 58](https://user-images.githubusercontent.com/73113013/204579318-1bca0626-3c16-43c9-bbba-4f93c160c34f.jpg)


### Tamagotchi have 3 key values: 

* Food
* Exercise 
* Pet

Those values are downgraded by 1 unit in every 10 seconds. User job is to keep those values above 0, otherwise Tamagotchi will run away. 

User can upgrade each values by individually or all in once doing certain interactive tasks, which are listed in own section.  

### SensorTag and Tamagotchi UI:


#### Tamagotchi UI show user key values, measurement from SensorTag data and two text box.

* Box 1: Shows battery status
* Box 2: Gives user instructions, encourages and verify identified actions


#### SensorTag also instructions and encourages user by Buzzer and two Led.

* Blink Led and warning sound, if some key value drop level 2
* Buzzer response for accepted actions

 
# Functionalities
### Full list of implemented functions

* Plays music and give audios signals by using SensorTag Buzzer

* Communicate with backend in both ways Wireless + UART

* Receive data from Tamagotchi backend server

     * Process data
     * Execute different Tasks based received data

* Menu controlled by auxButton and pwrButton

     * Initial state options are 
        * pwrButton long press --> shutdown
        * auxButton short press --> feed Tamagotchi
        * auxButton long press --> Menu state

     * Menu state options are 
        * pwrButton press --> mitä tekee
        * auxButton press --> mitä tekee

* State machine which controls all functions

* Measures temperature from Sensor Tag TMP007 sensor

* Measures brightness from Sensor Tag OPT3001 sensor. If there is too dark Tamagotchi going sleep

* Measures air pressure from Sensor Tag BMP280 sensor

* Reading battery data and keep user updated its state

* Informing user by Led, Buzzer and UI messages

* Sends bellow data to Tamagotchi backend server
    * SensorTag raw data from TMP007 OPT3001 BMP280 MPU9250 sensors
    * Key value increase commands which based user actions
    * Text based information about recognized user actions and other interactive information

* Measures movements from Sensor Tag MPU9250 sensor

* Recognises movements and made actions based that

# Motion measurement and functions


