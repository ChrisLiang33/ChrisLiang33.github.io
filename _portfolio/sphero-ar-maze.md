---
title: Augmented-Reality Maze for Sphero BOLT Navigation with Reachy Mini
card: AR Maze with Sphero and Reachy Mini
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
- Haptic feedback
- User study
- Reachy Mini
- Sphero BOLT
- OpenCV
hero:
  image: sphero-maze/maze-overlay.jpg
  alt: 'The view participants saw: a green maze drawn over live video of the floor, with the Sphero inside it'
  caption: 'What participants saw: the Reachy Mini''s camera view with the maze drawn in green. The Sphero is circled in blue.'
idea: 'A Reachy Mini robot watches a Sphero ball on the floor and draws a maze over its live video. The walls aren''t real, but the ball stops at them as if they were.


  **So when you hit a wall you can''t touch, how should the robot tell you?** We tried a vibration, a beep and nothing at all.'
how:
- name: Maze
  note: drawn on the live camera view. The floor itself stays empty.
- name: Study
  note: 12 people drove with a vibration, a beep or no warning. Ten picked vibration, though it didn't make them hit fewer walls.
- name: My part
  note: the game controller and the collision detection.
links:
- label: Read the paper (PDF)
  url: /files/sphero-ar-maze-hri.pdf
- label: Code on GitHub
  url: https://github.com/dp0920/HRI-Study
---
