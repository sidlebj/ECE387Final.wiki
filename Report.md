## Arduino Lightsaber Soundboard


1. [Introduction](https://github.com/sidlebj/ECE387Final/wiki/Report#introduction)  
2. [Background](https://github.com/sidlebj/ECE387Final/wiki/Report#background)  
3. [Equipment](https://github.com/sidlebj/ECE387Final/wiki/Report#equipment)  
4. [Procedure](https://github.com/sidlebj/ECE387Final/wiki/Report#procedure)  
5. [Code Explanation](https://github.com/sidlebj/ECE387Final/wiki/Report#code-explanation)  
6. [Results](https://github.com/sidlebj/ECE387Final/wiki/Report#results)  
7. [Conclusion](https://github.com/sidlebj/ECE387Final/wiki/Report#conclusion)  
8. [Resources](https://github.com/sidlebj/ECE387Final/wiki/Report#resources)  



## Introduction  
This prototype lightsaber soundboard includes high-quality and customizable sound and high quality sensor technology. Not to mention higher speaker quality, this project is a vast improvement over store-bought low quality lightsabers.

## Background 
Hasbro makes their lightsabers with low-tech clash and swing sensors that cannot be adjusted for sensitivity, and do not have programmable soundboards. This is how they keep their prices low, as well as with high volume manufacturing and cheaper, plastic hilts and cheaper speakers. This project was intended to give a lightsaber solution that is completely customizable and higher quality than Walmart lightsabers and to bridge the gap between ultra-high quality lightsabers and economy lightsaber toys in terms of price.

## Equipment

  * Arduino Pro Mini 3.3V 8MHz
  * Adafruit FX Sound Board
  * MPU6050 Accelerometer
  * 100 Ohm Resistor
  * 4.7kOhm Resistor
  * LED
  * Push Button
  * Wires
  * Speaker
## Procedure
 
## Code Explanation

## Results
Here is a link to the video demo: https://youtu.be/yI6-dfwmiuo

The Lightsaber works almost exactly the way it was intended. The only thing that I would fix would be the gap between the sounds, but that can easily be done by using a sound editing software and editing out the blank space in the .wav files stored in the Sound Board.  The sensitivity is a bit finicky and sometimes it can play a clash sound when you swing it too hard or a swing sound when you clash it too weakly, but fine-tuning of the code and the means of mounting the accelerometer can make short work of this problem.
## Conclusion  
Overall, I am proud of this lightsaber and plan to use the system in a future lightsaber hilt since it is in fact a lot cheaper than a sound board you can get from Ultrasabers or the Custom Saber Shop. 

## Resources   

Sound Board: https://learn.adafruit.com/adafruit-audio-fx-sound-board/triggering-audio

MPU6050: http://playground.arduino.cc/Main/MPU-6050#measurements

More MPU6050: http://diyhacking.com/arduino-mpu-6050-imu-sensor-tutorial/

Uploading sketches to Arduino Pro Mini using an Uno: http://www.instructables.com/id/Uploading-sketch-to-Arduino-Pro-Mini-using-Arduino/?ALLSTEPS
