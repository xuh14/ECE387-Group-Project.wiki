Introduction:


People go to gym and exercise for muscle training or other specific tasks such as endurance training. From beginner weightlifter to advanced bodybuilder, it can be seen that  exercise can improve muscularity generally, but the exercise itself may not be efficient enough as certain muscle parts don't get enough stimulation for better growth. To solve this problem, it requires a tempo that is designed for specific exercise as well as making sure each rep has reached required level such as high or low bound position. 

Our project proposed a product of smart coach that will monitor peoples exercises and generate training plan for the selected task. It mainly is consisted of several parts. First, there will be a general counter that record number of rep and set have done by the user. Second, we implement a tempo buzzer that has designed as 4/2/1 or other tempo such that buzzes four time to the top position, two counts down and one time hold. Through this way, it will make sure user will finish exercise in a more efficient way.

Specification for buzzers are shown below:

Strength: 4/2/1
Endurance: 6/2/1
Hypertrophy: 2/2/1

Third, time difference will be calculated from users time to reach top boundary with the expected time specified by the buzzer. So for 4/2/1 tempo, it will be calculated as the forth up count with the actual time user performs. Grade will be given based on time difference from each rep and set. It is implemented in a very simple way. Each exercise(Strength, Hypertrophy, or Endurance) are distributed evenly thus the output grade is the average of the three. For each set, we simply add all time difference for each exercise. From some test, people usually have around 0.5 - 1 s difference and thus when summing 12 reps, it will be a fair grade. Grade are displayed as standard letter grade from all colleges. 

Forth, lcds and keypad are used for user input. It simply takes in how many set users want to perform and number of rep are defined by the program as well as the tempo. Reps are standard size 12. As result suggests from different users use our product, they said it does make muscle training more efficient and effective.





The purpose of our design is to let people in gym do exercise in a more efficient way with our equipment named smart coach.

In our circuit design, we


**Components and Functions**

1.) UltraSonic Sensor

The main piece of equipment for this project in which the most information is drawn from is the ultrasonic sensor. Using the sensor, the user can calibrate the upper and lower bounds of an exercise motion, for example the lower bound for the bench press is having the bar touch the user's chest, and the upper bound being the bar up in the air with the user's arms fully extended. In the actual project, the first thing the user will do is calibrate the upper and lower bounds of the exercise movement. Once the actual workout begins, the user must complete each rep by moving to the lower bound first, followed by the upper bound in order to complete a repetition of an exercise.

![](https://5.imimg.com/data5/QM/IE/MY-54265201/ultrasonic-sensor-500x500.jpg)

2.) Accelerometer

Within our project, the accelerometer is used in order calculate the time difference between when the user starts a rep versus when the rep is completed. This information is continually incremented in order to get an idea of how long it took the user to complete the sets. If the user is struggling to match the counts of the buzzer with the actual completed reps, the accelerometer will know this from a decrease in acceleration and an increase in the time required to complete the exercise. This time difference information allows us to create a letter based grade for the user once his or her sets are finished.

![](https://www.makerfabs.com/image/cache/makerfabs/3-Axis%20Digital%20Accelerometer-%20ADXL346/3-Axis%20Digital%20Accelerometer-%20ADXL346_1-1000x750.JPG)

3.) Keypad

A 4x4 Matrix Keypad is the main form of user input for this project. When the user calibrates the upper and lower bounds for the exercise, the keypad is used to select the type of exercise(Strength, Hypertrophy, or Endurance), select the number of sets, and confirm them. The user can enter from 0-9 sets for each type of exercise.

![](https://core-electronics.com.au/media/catalog/product/cache/1/image/fe1bcd18654db18f328c2faaaf3c690a/3/8/3844-01_1.jpg)

![](https://github.com/xuh14/ECE387-Group-Project/blob/master/keypad.png)

4.) LCD Display

The 16x2 Liquid Crystal Display is used to display various amount of information to the user before, during, and after the workout. The LCD is responsible for telling the user when to calibrate the upper and lower bounds, showing the types of workouts and the number of sets, as well as the letter grade after the workout has been completed.

![](https://cdn.itead.cc/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/i/m/im120424005_1.jpg)

Lastly, a single LED is used and will blink when the user has passed the upper bound of the exercise motion and completed a repetition.

![](https://github.com/xuh14/ECE387-Group-Project/blob/master/LCD.png)
