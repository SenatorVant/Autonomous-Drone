# Autonomous Drone Project  
## *A machine that flies itself so I can blame it instead of myself*  

---

## What this is  

This project is an autonomous drone system built to handle flight, navigation, and obstacle avoidance without constant human input. The goal is simple: make a drone that can think fast enough to not immediately become expensive confetti.

It combines embedded systems, control theory, mechanical design, and just enough optimism to trust a spinning machine with propellers.

---

## Why I built it  

Because manual flying is fun until it meets a tree.

More seriously, this project explores how real-world autonomy works when physics, sensors, and code all argue with each other at the same time. It’s a hands-on attempt to bridge robotics theory with something that actually leaves the ground.

---

## Core idea  

Take input from the environment → process it in real time → make decisions → adjust flight → repeat faster than gravity can win.

If that loop breaks, you learn something. Usually the hard way.

---

## What it can do  

- Fly without direct manual control  
- Stabilize itself using onboard feedback loops  
- Detect obstacles and react before impact (most of the time)  
- Adjust position dynamically using sensor input  
- Attempt to stay airborne even when conditions disagree  

---

## How it works (high level, no magic, just math pretending to be magic)  

1. Sensors collect data about motion, orientation, and distance  
2. The flight controller processes everything in real time  
3. Control algorithms decide corrections using feedback loops  
4. Motors adjust thrust across propellers  
5. The drone either behaves correctly or teaches a lesson in humility  

---

## Tech behind it  

- Embedded programming in C++ / Arduino  
- High-level control logic in Python (when needed)  
- Flight controller with PID-based stabilization  
- Sensors including IMU and distance measurement systems  
- Mechanical design in Fusion 360 / SolidWorks  
- Fabrication using 3D printing and machining  

---

## What makes it interesting  

Most drones follow commands. This one tries to interpret reality fast enough to not crash into it.

It deals with noisy sensor data, unstable flight conditions, and the constant challenge of physics refusing to negotiate.

---

## Problems I ran into (and will probably keep running into)  

- Tiny measurement errors turning into big flight problems  
- Battery life that feels personally offended by ambition  
- Sensor noise that confidently lies about reality  
- Tuning PID controllers without entering emotional damage territory  
- Gravity being consistently overpowered and undefeated  

---

## What it represents  

This isn’t just a drone. It’s a test of whether software can keep hardware alive while both are actively trying to fail at the same time.

Also a reminder that “autonomous” really just means “eventually crashes less often.”

---

## What’s next  

- Smarter vision-based navigation  
- Better decision-making with onboard AI  
- Improved stability in chaotic environments  
- GPS-denied navigation experiments  
- Swarm behavior (because one unpredictable drone is never enough)  
