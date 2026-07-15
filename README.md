# Quadruped-spider-model

Parametric 3D model and mechanical design of an articulated quadruped robot with 3 degrees of freedom per leg, designed entirely in Fusion 360.

## Context

I started this project with the intention of making something functional. I wanted to get away from theory, which sometimes wraps us in a fictitious productivity. It was time to stop analyzing and jump into making something truly mine. So I decided to start a robotics project, a field completely unknown to me, which was perfect; I was looking to try new things. I set out to learn from scratch the different disciplines involved: design, physics, electronics, and programming. This was nothing more than a clear example of the Dunning-Kruger effect on my part. Although the initial ambition hasn't been achieved in the slightest, the project hasn't stayed at the starting line.

## Technical decisions

The goal is clear: to make a quadruped robot. I opted for a spider-shaped robot over others like Spot (with a mammal like shape) because the idea of having more degrees of freedom appealed to me, plus its resting position was more demanding.

<p align="center">
<img width="359" height="203" alt="image" src="https://github.com/user-attachments/assets/948c4679-5120-4230-bfc5-ddb2f6862303" />

My robot has three servomotors: one in the coxa that rotates around the Z-axis, and two others acting between the femur and the tibia of the robot, which are driven along the Y-axis. It is worth noting that I used MG996R servomotors as a reference for my 3D model. Additionally, I adopted standard proportions for the lengths of the tibia (1.1:1) and femur (1:1) with the intention of reducing both the torque and the force exerted on the motors.

I used Fusion as the modeling platform since I am familiar with it, and it allowed me to parameterize the different lengths in case any element needed to be resized.

## Result

This repository contains the base mechanical modeling files. The design was completed from scratch, keeping in mind physical limitations, hardware collisions, and assembly tolerances.

<img width="1209" height="692" alt="image" src="https://github.com/user-attachments/assets/a953f049-9636-44bd-b333-4b52959cc767" />
<img width="1527" height="703" alt="image" src="https://github.com/user-attachments/assets/d849c2de-cba7-4bef-a25f-4c4f7f505abb" />


## To do

Given that modeling was only step 1, I would like to resume the creation of the articulated movement pattern using inverse kinematics in ROS2, taking advantage of my knowledge of C++. Also, when the time comes, I want to properly educate myself on the electronics and the internal functioning of everything, which is by far the most unknown area of this project for me.
