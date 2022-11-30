# Preview 

Our course project was to create a virtual pet, in other words a Tamagotchi by using the TIDC-CC2650STK SensorTag. The Tamagotchi is hosted on a backend web server and our job was to communicate with it, with either a wireless or UART connection and keep the Tamagotchi alive by using the SensorTag's different sensors and buttons.

&nbsp;

<img src="https://www.ti.com/diagrams/tidc-cc2650stk-sensortag_1_main.gif" width="350" />
<img src="https://cdn.coolstuff.com/pub_images/original/18474_01.jpg?method=crop&type=auto&width=1200&height=630" width="350" />

&nbsp;

# Communication with SensorTag

### Communication with the web server had two options:

* With Wireless 6loWPAN using a ready-made library provided by course staff.

* With UART with a Node.js gateway. 

We implemented both, but wireless couldn't handle as many functions as we created.. So we used only UART in our final version.



### SensorTag functionalities:

Tamagotchi's functions are based mainly on data which is collected with the SensorTag's sensors. In the project we can use four sensors:

* TMP007: Temperature 

* OPT3001: Brightness

* BMP280: Air pressure

* MPU9250: Acceleration sensor and a gyroscope

And three other SensorTag functionalities: 

* Buzzer 

* Buttons

* LEDs


# Basic idea behind the Tamagotchi


![Image 29 11 2022 at 17 58](https://user-images.githubusercontent.com/73113013/204579318-1bca0626-3c16-43c9-bbba-4f93c160c34f.jpg)


### Tamagotchi has 3 key values: 

* Food
* Exercise 
* Pet

These values are decreased by 1 unit every 10 seconds. The users job is to keep the values above 0, otherwise the Tamagotchi will run away. 

The user can increase each value by doing certain interactive tasks, which are listed in their own section.  

### SensorTag and Tamagotchi UI:


#### The Tamagotchi UI shows user the key values and two text boxes. User can also view data from SensorTag's sensors as a graph.

* Box 1: Tells when a move has been recognized and when Tamagotchi is sleeping
* Box 2: Shows battery level and air pressure


#### SensorTag also instructs and encourages user with the Buzzer and two LEDs.

* LED blinks and a warning sound plays, if one of the key values drop to level 2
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

* Menu controlled with auxButton and powerButton

     * In the default state the options are 
        * pwrButton long press  --> Shutdown
        * auxButton short press --> Feed Tamagotchi
        * auxButton long press  --> Change to alternative menu state


     * In the alternative menu state options are 
        * pwrButton short press --> Play Take On Me
        * pwrButton long press  --> Shutdown
        * auxButton short press --> Play Mario
        * auxButton long press  --> Change to default menu state


* State machine(s) which controls all functions

* Measures temperature with SensorTag TMP007 sensor

* Measures brightness with SensorTag OPT3001 sensor. If ambient light is too low, the Tamagotchi goes to sleep

* Measures air pressure with SensorTag BMP280 sensor

* Informs user with LEDs, buzzer and UI messages

* Measures movement from Sensor Tag MPU9250 sensor

* Recognises movements and executes functions based on the recognized movements

# Motion detection and functions

Many of the Tamagotchi actions are based on user movements. To recognize these movements we use data form the SensorTag MPU9250 sensor.

### MPU9250 sensor measures these six values: 
     Acceleration in X-axis
     Acceleration in Y-axis
     Acceleration in Z-axis
     Gyroscope in X-axis
     Gyroscope in Y-axis
     Gyroscope in Z-axis

&nbsp;

<img src="https://miro.medium.com/max/1322/1*t83diIzYpPD7ObIGdSwnrQ.png" width="350" />

&nbsp;

To recognize different moves we tested several solutions and collected a lot of data with different movements and situations and analysed it with excel graphs.

<img width="350" alt="Screenshot 2022-11-29 at 21 59 39" src="https://user-images.githubusercontent.com/73113013/204635838-f4e8a25d-019c-4c58-a2e9-fb785370d261.png">


From that data, we were able to define error limits and test several data processing techniques. We calculated standard deviation and variance for the six values and used different size of data windows. We also tried calculating the average, but because the sensor measures acceleration, the average is always zero. Then we moved to calculating moving average constantly and start collecting data when the value changes enough. 

With these calculations, we created a few different type of functions to recognize moves and settled on a combination of the first and last solution, which worked the best. The other solutions could have been more accurate but we ran out of time. 

#### In the final version of the movement recognition uses the acceleration X, Y and Z values 

  * Pros and cons of different movement recognition algorithms
    
    * Standard deviation
       * \+ Simple to implement
       * \- Not as good as variance

    * Variance:
       * \+ Quite simple to implement and works well enough for simple, one axle moves
       * \- Measurement has to be started manually
       * \- Easy to cheat especially with more complex moves

    * Average
       * \- Does not work at all, because the average of acceleration when starting from a standstill and ending in a standstill is always zero.

    * Moving average with variance
       *  \+ Data collecting starts automatically
       *  \- Still can be cheated because we use the variance to detect the direction of the move


    * How it works in a nutshell:
       * First check if the values change
       * If the change is big enough, calculate moving average for each X Y Z value to eliminate some of the random spikes in the data
       * Then calculate the variance in acceleration for each axle
       * Determine the direction of movement based on the variance in the values of the different axis
       * Different variance values correspond to different moves, for example if the Z value changes a lot, that means it moved up or down


#### Recognizable movements and the corresponding functions
   * Stairs, jumping forward on table and lift up --> Exercise 
   * Slide on table --> Pet

# State machine

Draft and final:


<img width="338" alt="Screenshot 2022-11-29 at 22 29 15" src="https://user-images.githubusercontent.com/73113013/204641424-4a519dae-145e-4d08-87ae-260015b5cf1a.png">

# Summary

The project was fun and we were able to create basically all the functionalities we wanted to. We planned precise working steps and schedule before we started coding the project, which helped a lot. Still the last week was most labour intensive.

During the project, we faced some smallish problems but were able to solve them relatively quickly. We would have liked to make a more accurate motion detector, but we didn't have enough time for that.

### Schedule and division of labour

#### Schedule
  * Week 1: Data collection, creating needed algorithms and planning the state machine
  * Week 2: Main functionalities
  * Week 3: Main and additional functionalities
  * Week 4: Combining functionalities, fixing bugs, cleaning the code and fine tuning

#### Division of labour

Division of labour was quite clear from the beginning, as Antti has strong knowledge and experience in programming, so he was our main wizard. Antti was responsible of most of the coding and combining smaller functions together. Matias and Joonas helped Antti and created smaller functionalities for example movement detection algorithms and brightness detection, menu structure etc.

Coding was mainly handled in face-to-face work sessions, where we were able to share our ideas, find necessary information, test and debug the code. Some parts were done individually as well.

#### Roles:
   * Antti: Main Wizard i.e. Main coding + Connecting pieces together
   * Matias: Coding + Searching information + a bit of documentation
   * Joonas: Coding + majority of documentation




