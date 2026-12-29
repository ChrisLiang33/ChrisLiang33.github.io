---
title: Augmented-Reality Maze for Sphero BOLT Navigation with Reachy Mini
excerpt: A maze that exists only on video, and a study of how a robot should warn you about walls you can't touch.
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
- User study
hero:
  image: sphero-maze/maze-overlay.jpg
  alt: 'The view participants saw: a green maze drawn over live video of the floor, with the Sphero inside it'
  caption: 'What participants saw: the Reachy Mini''s camera view with the maze drawn in green. The Sphero is circled in blue.'
idea: >-
  A Reachy Mini robot watches a Sphero ball on the floor and draws a maze over its live video. The walls aren't real, but the ball stops at them as if they were.


  **So when you hit a wall you can't touch, how should the robot tell you?** We tried a vibration, a beep and nothing at all.
techniques:
- name: Augmented reality overlay
  note: The maze is drawn on the live camera view. The floor stays empty.
- name: Color tracking
  note: The ball glows red, and OpenCV finds it 15 times a second.
- name: Look-ahead collision check
  note: Looks half a second into the future to cover camera and Bluetooth delay.
- name: Wall sliding
  note: Only the part of the command that points into the wall is removed, so the ball glides along it.
- name: User study
  note: Everyone tried all three versions, so each person is compared with themselves.
highlights:
- big: "12 people"
  note: drove the maze in our study
- big: "10 of 12"
  note: picked vibration for one more maze, though it didn't make them hit fewer walls
- big: "My part"
  note: the game controller and the collision detection
tools:
- Reachy Mini
- Sphero BOLT
- Xbox controller
- OpenCV
- Bluetooth
- Python
links:
- label: Read the paper (PDF)
  url: /files/sphero-ar-maze-hri.pdf
- label: Code on GitHub
  url: https://github.com/dp0920/HRI-Study
---

![The setup: the Reachy Mini on a table looking down at the Sphero, and the same scene from the Sphero's side](/images/sphero-maze/setup.jpg)

<p class="project-caption">The setup, from behind the Reachy Mini (left) and from the Sphero's side (right).</p>
