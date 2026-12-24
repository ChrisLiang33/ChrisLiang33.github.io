---
title: Augmented-Reality Maze for Sphero BOLT Navigation with Reachy Mini
excerpt: A maze that exists only on video, and a 12-person study of how a robot should warn you about walls you can't touch. Ten of 12 chose vibration over sound or no warning.
collection: portfolio
category: Robotics
order: 5
thumb: portfolio/sphero-maze.jpg
field: Human-robot interaction
when: Fall 2026
where: 'CS 133: Human Robot Interaction, Tufts University'
team: Darien Parris and Julia Morville
tech:
- Augmented reality
- OpenCV
- Collision avoidance
- Haptics
- Bluetooth
- Python
- User study
---

![The view participants saw: a green maze drawn over live video of the floor, with the Sphero inside it](/images/sphero-maze/maze-overlay.jpg)
*What participants saw: the Reachy Mini's camera view with the maze drawn in green. The Sphero is circled in blue.*

A Reachy Mini robot watches a Sphero BOLT on the floor and draws a maze over its live video. The walls exist only on screen, yet the Sphero stops at them and slides along them as if they were solid. People steer it over Bluetooth with a game controller.

We used it to ask one question: **when a wall exists only on screen, how should the system tell you that you hit it?**

## System

- OpenCV finds the Sphero in the camera image 15 times per second.
- The collision rule looks 0.5 s ahead (T = 0.5 s) to cover camera delay, Bluetooth delay and braking distance.
- The rule is identical in every round. Only the warning changes: controller vibration, a beep, or nothing.

![The setup: the Reachy Mini on a table looking down at the Sphero, and the same scene from the Sphero's side](/images/sphero-maze/setup.jpg)
*The setup, from behind the Reachy Mini (left) and from the Sphero's side (right).*

## Results

Twelve people drove all three conditions.

- **Preference:** 10 of 12 chose vibration for one more maze (p < .001).
- **Enjoyment:** ratings differed across the three rounds (p = .011) and were highest with vibration.
- **Performance:** neither warning reduced how often people pushed into walls (p = .93).

So the vibration felt better, but it did not make people drive better.

## My part

I connected the game controller and implemented the collision detection.

[Read the paper (PDF)](/files/sphero-ar-maze-hri.pdf) · [Code on GitHub](https://github.com/dp0920/HRI-Study)
