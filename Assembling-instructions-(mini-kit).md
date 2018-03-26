Understand the pinouts of each component in the kit. Understand how they are connected in the block diagram and in reality. Later you may change the configuration, however the corresponding pin numbers in code should also be updated. 
![img](https://github.com/borntoleave/catMini/blob/master/Images/blockDiagram.png)

# Circuit
1. Solder the PCA9685 servo board. Note that only the capacitor and the middle two 3 x 4 pin blocks are used. Pay attention to the sign of the lead on the board and the capacitor. If you're not sure, search the wiki for polarized capacitors. 
![img](https://github.com/borntoleave/catMini/blob/master/Images/1.jpg)

The back side of the soldered board.
![img](https://github.com/borntoleave/catMini/blob/master/Images/2.jpg)

The front side of the soldered board.
![img](https://github.com/borntoleave/catMini/blob/master/Images/3.jpg)

2. Solder the MPU6050 board to the PCA9685 board. They are connected through I<sup>2</sup>C interface. Link their Vcc, GND, SDA, SCL, pins with ribbon cables. Later, the INT pin on MPU6050 will be linked to pin 2 of the Arduino Pro mini. Follow the board's direction and the wiring order shown in the picture. 
![img](https://github.com/borntoleave/catMini/blob/master/Images/4.jpg)

3. Solder the infrared receiver to Arduino Pro mini. Recognize its pin names in the following picture. 
![img](https://github.com/borntoleave/catMini/blob/master/Images/irPin.png)

The signal pin should be soldered to pin 5 of Arduino. Vcc and GND should be soldered to the same side with Vcc pin. After soldering, bend the IR receiver so that its face is exposed outward. Make sure the three pins are well separated.
![img](https://github.com/borntoleave/catMini/blob/master/Images/5.jpg)

Solder the buzzer and the INT wire of MPU6050 before or after soldering on the IR receiver. Again, pay attention to the positive and negative sign on the buzzer. Its positive should go into pin 4 on Arduino. 
![img](https://github.com/borntoleave/catMini/blob/master/Images/6.jpg)

4. Solder the Arduino Pro mini to PCA9685 board. They are connected through I<sup>2</sup>C interface. Link their Vcc, GND, SDA(A4), SCL(A5) pins with ribbon cables. Depending on the version of Arduino Pro mini（or other micro-controller boards), the pin definition and location of SDA and SCL may vary. Also notice that the VCC and GND have been occupied by the IR receiver, so you may solder the wires on its exposed pin legs. 

Connect the V+ pin on PCA9685 to the Raw pin on Arduino and solder. There're two V+ pins on the PCA9685. Use the side shown in the following image. 
![img](https://github.com/borntoleave/catMini/blob/master/Images/7.jpg)

5. Solder on the power supply. The positive wire from battery pack will go through a slide switch, then connect to the other V+ on the PCA9685. 
![img](https://github.com/borntoleave/catMini/blob/master/Images/8.jpg)

Now the circuit part of CatMini is done! Double check with the block diagram to make sure every connection is correct. 
![img](https://github.com/borntoleave/catMini/blob/master/Images/9.jpg)

6. Install the circuit on to the frame. There are several types of screws used in the kit. Compare and recognize their actual sizes.  
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3617.jpg)

Arrange the circuit boards on the frame with the following orientation. Use self-tapping screws to fix them to the frame.
![img](https://github.com/borntoleave/catMini/blob/master/Images/10.jpg)

Cut excessive pin legs and lay the Arduino flat on the frame. Push the board into the slot and fix it with screws on the side. Screw in the MPU6050 next to it.
![img](https://github.com/borntoleave/catMini/blob/master/Images/11.jpg)

7. Install the battery holder to the frame.
![img](https://github.com/borntoleave/catMini/blob/master/Images/12.jpg)

Side view of the control module. 
![img](https://github.com/borntoleave/catMini/blob/master/Images/13.jpg)

# Body Frame
![img](https://github.com/borntoleave/catMini/blob/master/Images/14.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/15.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3599.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3601.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3602.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3603.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3604.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3605.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3607.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3608.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3609.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3610.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3611.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3612.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3613.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3614.jpg)
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3615.jpg)

After finishing the whole installation process, you may glue the slide switch to the battery holder. 
![img](https://github.com/borntoleave/catMini/blob/master/Images/IMG_3616.jpg)