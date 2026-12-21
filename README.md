# Agility – CS 104 Robotics Triathlon, Sprint 3

**Course:** CS 104 01 – Introduction to Problem Solving, Monmouth University  
**Robot:** Sphero BOLT (BP-BA5E)  
**Software:** Sphero Edu app (block code)

## The Event

Our robot runs the obstacle course. It starts in a square, gets around 3 objects without hitting them, goes over the ramp, and then knocks over as many pins as it can. Points are added for each object avoided and each pin knocked over.

## Our Group (4 Guys 1 Computer)

| Name | Role |
|---|---|
| Asher Burgess | Documentation (design document, GitHub) |
| Matthew Cavihas | Programmer |
| Emmanuel Ime | Tester |
| Kevin Rodriguez | Tester |

## How the Code Works

The robot rolls at set angles and times to weave around the objects, speeds up to get over the ramp, and then goes full speed at the pins.

| Step | Block | What it does |
|---|---|---|
| 1 | stabilization on | Keeps the heading steady |
| 2 | main LED pink | Easy to see on the course |
| 3 | roll 0° at 70 speed for 2.42s | Leg 1 |
| 4 | roll 90° at 70 speed for 2.58s | Leg 2, right turn |
| 5 | roll 3° at 70 speed for 2.9s | Leg 3 |
| 6 | roll 93° at 110 speed for 3.87s | Leg 4, faster for the ramp |
| 7 | roll 225° at 255 speed for 4s | Full speed at the pins |

## How to Run It

Place the robot in the start square, tap **Aim** in Sphero Edu and point the blue tail light toward you so 0° points toward the first part of the course, then tap **Start**.

## Files

| File | Description |
|---|---|
| Sprint3_Agility_Design_Document.docx | System Design Document |
| Agility_Flowchart.drawio / .png | Flowchart made in draw.io |
| Agility_Gantt.png | Gantt chart |
| Agility.png | Live Sensor Data from our test run |
| Agility_Run_Video.mp4 | Video of our test run |
