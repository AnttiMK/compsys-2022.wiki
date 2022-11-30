# Preview 

Our project was to create a virtual pet, in other words a Tamagotchi by using TIDC-CC2650STK SensorTag. Tamagotchi was hosted on a backend web server and our job was to communicate with it, with either a wireless or UART connection and keep it alive by using the SensorTag's different sensors and buttons.

&nbsp;

<img src="https://www.ti.com/diagrams/tidc-cc2650stk-sensortag_1_main.gif" width="350" />
<img src="https://cdn.coolstuff.com/pub_images/original/18474_01.jpg?method=crop&type=auto&width=1200&height=630" width="350" />

&nbsp;

# Communication with SensorTag

### Communication with the web server had two options:

* By Wireless 6loWPAN using a ready-made library provided by course staff.

* By UART with a Node.js gateway. 

We implemented both, but Wireless couldn't handle as many functions as we created.. So we used only UART in our final version.



### SensorTag functionalities:

Tamagotchi's functions are based mainly on data which is collected by SensorTag's sensors. In project we use four sensors:

* TMP007: Temperature 

* OPT3001: Brightness

* BMP280: Air pressure

* MPU9250: Acceleration sensor and a gyroscope

And four other SensorTag functionalities: 

* Buzzer 

* Battery 

* Buttons

* LEDs


# Basic idea behind the Tamagotchi


![Image 29 11 2022 at 17 58](https://user-images.githubusercontent.com/73113013/204579318-1bca0626-3c16-43c9-bbba-4f93c160c34f.jpg)


### Tamagotchi has 3 key values: 

* Food
* Exercise 
* Pet

Those values are decreased by 1 unit every 10 seconds. The users job is to keep those values above 0, otherwise the Tamagotchi will run away. 

User can rise each value by doing certain interactive tasks, which are listed in its own section.  

### SensorTag and Tamagotchi UI:


#### The Tamagotchi UI shows user the key values and two text boxes. User can also plot data from SensorTag's sensors.

* Box 1: Shows battery level
* Box 2: Gives user instructions, encourages the user and verifies identified actions


#### SensorTag also instructs and encourages user with the Buzzer and two LEDs.

* LED blinks and warning sound plays, if one of the key values drop to level 2
* Buzzer beeps for accepted actions

 
# Functionalities
### Full list of implemented functions:

* Plays music and gives audio signals with the SensorTags Buzzer

* Communicate with backend in 2 ways : Wireless + UART

* Receives the following data from the backend server

     * A warning message when a value drops to level 2

* Sends the following data to Tamagotchi backend server

    * Raw SensorTag data from TMP007, OPT3001, BMP280 and MPU9250 sensors
    * Increases key values based on recognized moves and actions
    * Text based information about recognized user actions and other interactive information, such as battery level

* Menu controlled with auxButton and pwrButton

     * Initial state options are 
        * pwrButton long press --> shutdown
        * auxButton short press --> feed Tamagotchi
        * auxButton long press --> Menu state

     * Menu state options are 
        * pwrButton press --> mitä tekee
        * auxButton press --> mitä tekee

* State machine which controls all functions

* Measures temperature with SensorTag TMP007 sensor

* Measures brightness with SensorTag OPT3001 sensor. If ambient light is low enough, the Tamagotchi goes to sleep

* Measures air pressure with SensorTag BMP280 sensor

* Informs user with LEDs, buzzer and UI messages

* Measures movement from Sensor Tag MPU9250 sensor

* Recognises movements and acts based on that

# Motion detection and functions

Many of the Tamagotchi actions are based on user movements. To recognize those movements we use data form the SensorTag MPU9250 sensor.

#### MPU9250 sensor measures these six values: 
     Acceleration in X-axis
     Acceleration in Y-axis
     Acceleration in Z-axis
     Gyroscope in X-axis
     Gyroscope in Y-axis
     Gyroscope in Z-axis

&nbsp;

<img src="https://miro.medium.com/max/1322/1*t83diIzYpPD7ObIGdSwnrQ.png" width="350" />

&nbsp;

To recognize different moves we tested several solutions and collected a lot of data with different movements and situations. 

First we collected data and analysed it with plots 

<img width="350" alt="Screenshot 2022-11-29 at 21 59 39" src="https://user-images.githubusercontent.com/73113013/204635838-f4e8a25d-019c-4c58-a2e9-fb785370d261.png">


From that data, we were able to define error limits and test several data processing techniques. We calculated standard deviation and variance for the six values, which we received form movement sensor and used different size of data windows. We also tried calculating the average, but because the sensor measures acceleration, the average is always zero.

From those calculations, we created couple different type of functions to recognize moves and ended up with a final solution, which worked best.


#### In the final version of the motion detector we only use the Acceleration X, Y and Z values 
   * Floating average for each X Y Z value
   * Limit values to recognize users faulty movements
   * Variance calculation to process the raw data
   * Main motion detector, which takes the processed data and then does different actions based on what move was recognized.


#### Recognized movements and the corresponding actions
   * Stairs --> Exercise 
   * Something --> Pet
   * Something --> Play music

# State machine

Draft and final version


<img width="338" alt="Screenshot 2022-11-29 at 22 29 15" src="https://user-images.githubusercontent.com/73113013/204641424-4a519dae-145e-4d08-87ae-260015b5cf1a.png">

# Summary

The project was fun and we were able to create all the functionalities we wanted to. We planned precise working steps and schedule before we started coding the project, which helped a lot.

During the project, we faced some small problems but were able to solve them relatively quickly. We would have liked to make a more accurate motion detector, but we didn't have enough time for that.

### Schedule and division of labor

#### Schedule
  * Week 1: Data collection, creating needed algorithms and planning the state machine
  * Week 2: Main functionalities
  * Week 3: Main and additional functionalities
  * Week 4: Combining functionalities, fixing bugs and fine tuning

#### Division of labor

Division of labor was quite clear from the beginning, Antti has strong knowledge and experience in programming, so he was our main wizard. Antti was responsible of main code and combining smaller functions together. Matias and Joonas helped Antti and created smaller functionalities for example Movement and Brightness detection, Menu structure etc.

Coding was mainly handled in face-to-face work sessions, where we were able to share ideas, find necessary information, test and debug the code. 

#### Roles:
   * Antti: Main Wizard i.e. Main coding + Connecting pieces together
   * Matias: Coding + Searching information + a bit of documentation
   * Joonas: Coding + majority of documentation




