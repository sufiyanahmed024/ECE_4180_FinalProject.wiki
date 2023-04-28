# Distance Sensing Robot with Voice Control

**Team Members: Sufiyan Ahmed, Ashwin Kulkarni, Chinmay Galande, Anirudh Arunkumar**

**Georgia Insitute of Tehcnology**

Watch Presentation/Demo below:

Presentation: add link

Demo: add link

**INSERT IMAGE OF ROBOT**

## Table of Contents

* [Introduction](##Introduction)
* [Parts List](##Parts List)
* [Schematics & Connection Guides](##Schematics & Connection Guides)
* [Source Code](##Source Code)
* [Conclusion & Future](##Conclusion & Future)
* [References](##References)

## Introduction

Over time, many different types of autonomous robots have entered the market, each with different uses and purposes. Some are just toys used purely for entertainment. Some have actual functions, such as a Roomba which uses sensors and cameras to detect its surroundings and navigate them whilst vacuuming. Using this as the primary motivation behind our project, we came up with the idea of designing a robot that will be able to autonomously navigate its surroundings and avoid obstacles, as well as be manually controlled using voice commands.

**INSERT IMAGE/VIDEO OF ROOMBA**

The robot can either be run in autonomous mode or take voice commands from the MIT App Inventor. In autonomous mode, it will be using the UltraSonic sensor to detect the distance between it and any objects in front of it. Once it detects an object within around 25 cm, it will change direction and then start moving in a straight line once again. It can also take basic voice commands such as "Forward" and "Reverse" from the MIT App Inventor which is sent over Bluetooth to the HC05 Bluetooth module, which then is sent to the mbed and controls the movement of the robot.

Block Diagram:

Insert Here

## Parts List


