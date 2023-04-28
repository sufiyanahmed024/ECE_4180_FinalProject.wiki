# Distance Sensing Robot with Voice Control

**Team Members: Sufiyan Ahmed, Ashwin Kulkarni, Chinmay Galande, Anirudh Arunkumar**

**Georgia Insitute of Tehcnology**

Watch Presentation/Demo below:

Presentation: add link

Demo: add link

**INSERT IMAGE OF ROBOT**

## Table of Contents

* [Introduction](#Introduction)
* [Parts List](#Parts-List)
* [Schematics & Connection Guides](##Schematics & Connection Guides)
* [Source Code](##Source Code)
* [Conclusion & Future](##Conclusion & Future)
* [References](##References)

## Introduction

Over time, many different types of autonomous robots have entered the market, each with different uses and purposes. Some are just toys used purely for entertainment. Some have actual functions, such as a Roomba which uses sensors and cameras to detect its surroundings and navigate them whilst vacuuming. Using this as the primary motivation behind our project, we came up with the idea of designing a robot that will be able to autonomously navigate its surroundings and avoid obstacles, as well as be manually controlled using voice commands.

**INSERT IMAGE/VIDEO OF ROOMBA**

The robot can either be run in autonomous mode or take voice commands from the MIT App Inventor. In autonomous mode, it will be using the UltraSonic sensor to detect the distance between it and any objects in front of it. Once it detects an object within around 25 cm, it will change direction and then start moving in a straight line once again. It can also take basic voice commands such as "Forward" and "Reverse" from a voice control app developed on MIT app inventor which is sent over Bluetooth to the HC05 Bluetooth module, which then is sent to the Mbed and controls the movement of the robot.

Block Diagram:

Insert Here

## Parts List

* Mbed LPC1768: https://www.sparkfun.com/products/9564
* HC05 Bluetooth Module: https://www.amazon.com/dp/B01G9KSAF6?ref_=cm_sw_r_apin_dp_SGQDTV4FKYGVVJGF532X
* Jumper Wires: https://www.sparkfun.com/products/124, https://www.sparkfun.com/products/11026, https://www.sparkfun.com/products/12794
* Ultrasonic Sensor (HC-SR04): https://www.digikey.com/en/products/detail/osepp-electronics-ltd/HC-SR04/11198533
* H-Bridge (SparkFun Motor Driver): https://www.sparkfun.com/products/14450
* DC Motor (DG01D) x2: https://www.sparkfun.com/products/13302
* Rubber Wheels x2: https://www.sparkfun.com/products/13259
* Shadow Chassis: https://www.sparkfun.com/products/13301
* AAA Batteries x4: https://www.amazon.com/Panasonic-Batteries-Carbon-Triple-Battery/dp/B01N03FJCH/ref=sr_1_6_mod_primary_new?keywords=aaa+batteries&qid=1682708566&s=electronics&sbo=RZvfv%2F%2FHxDF%2BO5021pAnSA%3D%3D&sprefix=aaa+b%2Celectronics%2C170&sr=1-6



