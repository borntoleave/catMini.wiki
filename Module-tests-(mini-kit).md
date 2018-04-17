# 1. Add library dependencies. 

Note: If​ you have previously added other libraries and see error message "XXX library is already installed", ​​​​delete the previous libraries on your computer first (instruction:​​ https://stackoverflow.com/questions/16752806/how-do-i-remove-a-library-from-the-arduino-environment). I would recommend you delete them before adding, including your modified CatMini contents. 

1. Go to the library manager of Arduino IDE (instruction: https://www.arduino.cc/en/Guide/Libraries), search and install Adafruit PWM servo driver and IRremote.

2. Go to https://github.com/jrowberg/i2cdevlib, download the zip file and unzip. 

3. Add .ZIP library, find MPU6050/ and I2Cdev/ ​in​ the Arduino folder. ​Add them one by one.​

​4. Download a fresh ​CatMini repository from GitHub. Choose board as "Arduino pro or pro mini". ​C​ompile writeConst.ino and CatMini.ino. There should be no error message and shows usage percentage. ​(The libraries shouldn't appear in your CatMini folder)

# 2. Calibrate MPU6050 and write other constants. 

1. Install all the circuit components onto the frame, then connect Arduino to your laptop through USB.

2. In Arduino IDE, select port with the keyword "usb".

3. Open the sketch **writeConst.ino**. If it's your first time uploading this sketch onto the board, change the INIT to be true
```c
#define INIT true
```

4. After successfully uploading the sketch, open the **Serial Monitor** under **Tools**. Choose baud rate to be 57600, or the same number in
```c  
Serial.begin(57600);
```
You should see several messages indicating the calibration process. There are 6 parameters to be calibrated. Make sure that the MPU6050 board is flat and still, and the chips are on the top. Wait until all numbers appear. Then the calibration will be saved to the board. 

```
......

123456
```

5. Then open **catMini.ino**. Upload the sketch. 

**Notice**: If it's your first time uploading this sketch to the board, the servos are not calibrated. They could rotate to any angle and cause damage. Take off the whole legs from shoulder servos to make sure every servo can rotate freely.

6. After uploading, you should hear the opening music. The servos will rotate at once then stop at certain angle. Open the serial monitor and enter letter 'c', to start the calibration process.

7. In serial monitor, it will show the list of calibration values for each servo. 

```
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15
0 0 0 0 0 0 0 0 0 0  0  0  0  0  0  0
```

The first row are the servo indexes shown in the image. The second row are the initial calibration values to be tuned. 8 ~ 11 are shoulder servos, 12 ~ 15 are knee servos, arranged in clockwise order. Other indexes are reserved for more advanced models. 

**Note**: there's a lookup table between the joint indexes and servo driver board's pin indexes, so the two numbering systems are not matching in the image.
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3615.jpg)

8. Clip on the limbs to the servos as the following image, without forcing the servos to rotate. Try to align them closest to right angles (90 degrees). Then we will tune the calibration to make perfect right angles. The reference frame is the left front leg with servo 8 and 12. The limb's rotation direction is the same as in polar coordinates, i.e. counterclockwise. The other limbs' directions are symmetric to it.
![img](https://github.com/borntoleave/catMini/blob/master/Images/calibration.png)

9. In the serial monitor, type 'c[servoIdx] [calibrationAngle]' to rotate each servo. For example,

`
c8 5
`
will rotate shoulder servo 8 by 5 degrees counterclockwise. 

`
c15 -3
`
will rotate keen servo 15 by 3 degrees counterclockwise. 

Think about the direction system clearly.

10. You can screw on each servo after tuning it. Enter letter 's' to save the calibration. Keep the robot flat during the process, or the self-balancing behavior will be triggered and you have to re-enter letter 'c' to start over.

After fine-tuned all limbs' angles, enter 's' in case that you forgot to save one calibration.

11. You can enter 'g[gait]' or 'p[posture]' in serial monitor to trigger various behaviors. 'd' is always good if you want to calm the robot down. 
* bd: bound
* tr: trot
* wk: walk
* cr: crawl
* bk: back
* suffix L/R means turning left/right with current gait.
* from bound to back, it (roughly) follows a trend of reducing speed.

A more detailed abbreviation table can be found in the sketch.

12. You can also control the robot with IR remote. 

**Note**: The fluorescent light may interfere the IR signal. You can point the remote closer to the IR sensor for better controlling.

![img](https://github.com/borntoleave/catMini/blob/master/Images/remote1.jpg)

Consider to re-design the key map as one creative project.

![img](https://github.com/borntoleave/catMini/blob/master/Images/remote2.jpg){:height="50%" width="50%"}
 

 