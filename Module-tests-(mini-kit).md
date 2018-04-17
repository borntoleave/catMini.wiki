# 1. Add library dependencies. 

Note: If​ you have previously added other libraries and see error message "XXX library is already installed", ​​​​delete the previous libraries on your computer first (instruction:​​ https://stackoverflow.com/questions/16752806/how-do-i-remove-a-library-from-the-arduino-environment). I would recommend you delete them before adding, including your modified CatMini contents. 

1. Go to the library manager of Arduino IDE (instruction: https://www.arduino.cc/en/Guide/Libraries), search and install Adafruit PWM servo driver and IRremote.

2. Go to https://github.com/jrowberg/i2cdevlib, download the zip file and unzip. 

3. Add .ZIP library, find MPU6050/ and I2Cdev/ ​in​ the Arduino folder. ​Add them one by one.​

​4. Download a fresh ​CatMini repository from GitHub. Choose board as "Arduino pro or pro mini". ​C​ompile writeConst.ino and CatMini.ino. There should be no error message and shows usage percentage. ​(The libraries shouldn't appear in your CatMini folder)

# 2. Calibrate MPU6050 and write other constants. 

1. Install all the circuit components onto the frame, then connect Arduino to your laptop through USB.

2. In Arduino IDE, select port with the keyword "usb".

3. Open the sketch writeConst.ino. If it's your first time uploading this sketch unto the board, change the INIT to be true
```c#define INIT true```