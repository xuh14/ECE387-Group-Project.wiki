**Introduction and Overview**


People go to gym and exercise for muscle training or other specific tasks such as endurance training. From beginner weightlifter to advanced bodybuilder, it can be seen that  exercise can improve muscularity generally, but the exercise itself may not be efficient enough as certain muscle parts don't get enough stimulation for better growth. To solve this problem, it requires a tempo that is designed for specific exercise as well as making sure each rep has reached required level such as high or low bound position. 

Our project proposed a product of smart coach that will monitor peoples exercises and generate training plan for the selected task. It mainly is consisted of several parts. First, there will be a general counter that record number of rep and set have done by the user. Second, we implement a tempo buzzer that has designed as 4/2/1 or other tempo such that buzzes four time to the top position, two counts down and one time hold. Through this way, it will make sure user will finish exercise in a more efficient way.

Specification for buzzers are shown below:

Strength: 4/2/1
Endurance: 6/2/1
Hypertrophy: 2/2/1

Third, time difference will be calculated from users time to reach top boundary with the expected time specified by the buzzer. So for 4/2/1 tempo, it will be calculated as the forth up count with the actual time user performs. Grade will be given based on time difference from each rep and set. It is implemented in a very simple way. Each exercise(Strength, Hypertrophy, or Endurance) are distributed evenly thus the output grade is the average of the three. For each set, we simply add all time difference for each exercise. From some test, people usually have around 0.5 - 1 s difference and thus when summing 12 reps, it will be a fair grade. Grade are displayed as standard letter grade from all colleges. 

Forth, lcds and keypad are used for user input. It simply takes in how many set users want to perform and number of rep are defined by the program as well as the tempo. Reps are standard size 12. As result suggests from different users use our product, they said it does make muscle training more efficient and effective.








**Components and Functions**

1.) UltraSonic Sensor

The main piece of equipment for this project in which the most information is drawn from is the ultrasonic sensor. The sensor works by transmitting and receiving ultrasonic waves to calculate the distance between the sensor and a physical object. Using the sensor, the user can calibrate the upper and lower bounds of an exercise motion, for example the lower bound for the bench press is having the bar touch the user's chest, and the upper bound being the bar up in the air with the user's arms fully extended. In the actual project, the first thing the user will do is calibrate the upper and lower bounds of the exercise movement. Once the actual workout begins, the user must complete each rep by moving to the lower bound first, followed by the upper bound in order to complete a repetition of an exercise.

![](https://i2.wp.com/randomnerdtutorials.com/wp-content/uploads/2013/11/ultrasonic-sensor-with-arduino-hc-sr04.jpg?ssl=1)

2.) Accelerometer

Within our project, the accelerometer is used in order calculate the angle offset from the ultrasonic sensor between when the user starts a rep versus when the rep is completed. This information is continually incremented in order to get an idea of how long it took the user to complete the sets. If the user is struggling to match the counts of the buzzer with the actual completed reps, the accelerometer will know this from a decrease in acceleration and an increase in the time required to complete the exercise. This time difference information allows us to create a letter based grade for the user once his or her sets are finished. Lastly, the accelerometer is also used to calculate the angle at which the motion of the exercise is done, which factors into the final grade.

![](https://cdn.sparkfun.com/assets/learn_tutorials/2/4/9/mma8452q-hookup_bb.png)

3.) Keypad

A 4x4 Matrix Keypad is the main form of user input for this project. When the user calibrates the upper and lower bounds for the exercise, the keypad is used to select the type of exercise(Strength, Hypertrophy, or Endurance), select the number of sets, and confirm them. The user can enter from 0-9 sets for each type of exercise.

![](https://github.com/xuh14/ECE387-Group-Project/blob/master/keypad.png)

4.) LCD Display

The 16x2 Liquid Crystal Display is used to display various amount of information to the user before, during, and after the workout. The LCD is responsible for telling the user when to calibrate the upper and lower bounds, showing the types of workouts and the number of sets, as well as the letter grade after the workout has been completed.

![](https://github.com/xuh14/ECE387-Group-Project/blob/master/LCD.png)

Lastly, a single LED is used and will blink when the user has passed the upper bound of the exercise motion and completed a repetition.


![](https://github.com/xuh14/ECE387-Group-Project/blob/master/Device_Actual.JPG?raw=true)


**Cost**                       

Arduino Uno - $12               

Ultrasonic Sensor - $5          

Accelerometer - $8              

4x4 Matrix Keypad - $6       

16x2 LCD Display - $10

Jumper Wires (50) - $5

**Total Cost - $47**



**Time Log**

![](https://github.com/xuh14/ECE387-Group-Project/blob/master/Screen%20Shot%202019-05-18%20at%204.15.57%20AM.png?raw=true)


**Design Diary**

1.) Implement a way for the motion of a specific exercise, in our case the bench press, to be analyzed and recorded. For this we decided to use an ultrasonic sensor which would calculate the distance between the beginning and end of a rep (3/4 - 3/16)

2.) Implement a piezo buzzer to generate sounds that could be used to determine when the exercise would start, the number of counts up, the number of counts down, and the number of resting counts (3/17 - 3/23)

3.) Use an accelerometer with Arduino's millis() function in order to determine the angle at which the motion of the exercise was completed, as well as the time used to complete each repetition (3/24 - 4/6)

4.) Implement the keypad to allow the user to have a choice in the type of workout to be completed: strength, endurance, or hypertrophy, as well as inputting the number of sets of each workout type to be completed (4/7 - 4/13)

5.) Implement a grading system, giving feedback to the user based on how long each set took to be completed and the quality of the set (4/14 - 4/24)

6.) Use an LCD display to show important information to the user, such as what types of exercises would like to be completed, the number of sets of each workout, when to start the workout, when to rest, and the grade received (4/25 - 5/2)

7.) Testing and troubleshooting the device for additional problems by going to the rec center and testing the device (5/3 - 5/10)

**Obstacles**

One of the primary obstacles in the creation of this system was the ultrasonic sensor. Because the sensor uses ultrasonic sound waves to calculate a distance, having multiple other sources of noise in a room caused the accuracy of the measurements to be skewed. In addition, if the surface that the ultrasonic sensor was reading from wasn't mostly/completely flat, the distance would tend to be either too large or too small, making the calibration of the lower and upper bounds difficult.

The structure of the device also became a concern. With the use of the Arduino Microcontroller, two sensors, an LCD display and a keypad, the device became quite large when it was finished. We were able to attach it to a bar for testing using some tape and some sponges, but this was not a long term solution and proved tedious to mount/unmount to a barbell.

**Video Demo**

Here is a video demo of our device on a barbell:

[Link](https://www.youtube.com/watch?v=UjCXsxNpHbc&list=LLlbFd0xNvqM3GjUUfJgCgIg&index=2&t=214s)




**Conclusion**

Overall, we are happy with the work we have put in and the results we have achieved. Our device works the way we originally intended it to, and we gave ourselves enough time to find problems and fix them before we needed to present our final device. Building a device like this has shown us how difficult it can be to engineer a working embedded system, no matter how simple or complex the idea/design is. If we did this project again, we would have most likely swapped the ultrasonic sensor for an IR sensor, as it would most likely provide more accurate distance readings without the hassle of worrying about outside forces skewing our calibration values. However, using the ultrasonic sensor did prove to be useful for our specific implementation.
