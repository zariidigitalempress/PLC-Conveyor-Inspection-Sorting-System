Automated Conveyor Inspection & Sorting System

Project Overview

An automated PLC-controlled conveyor workcell developed as part of ECET 3308 — Robotics and Programmable Logic Controllers at the University of Arkansas at Little Rock.

The system automates washer dispensing, thickness inspection, material identification, and sorting using an Allen-Bradley PLC and Rockwell Studio 5000 Logix Designer.

System Features

* Automated washer dispensing and conveyor control
* Thickness inspection for 8 mm washers
* Rejection of incorrect washer thicknesses
* Metal and plastic material identification
* Automated sorting using solenoid-controlled flippers
* Individual classification counters
* Start/Stop control logic
* Continuous processing cycles

Technologies & Equipment

* Allen-Bradley PLC
* Rockwell Studio 5000 Logix Designer
* Ladder Logic Programming
* Photoelectric Sensors
* Inductive Sensors
* Motor-Driven Height Gauge
* Solenoids and Conveyor Motors

Program Design

The final program consists of 34 ladder logic rungs incorporating:

* Boolean control logic
* On-delay timers (TON)
* Count-up counters (CTU)
* One-shot instructions (ONS)
* Latch and unlatch instructions (OTL/OTU)
* Sequential process control
* Physical input and output mapping

System Operation

1. Initialize the height gauge.
2. Dispense a washer onto the conveyor.
3. Detect and position the washer for thickness inspection.
4. Measure washer thickness.
5. Identify the washer material.
6. Route the washer to the metal, plastic, or rejection destination.
7. Record the classification and repeat the cycle.

Repository Contents

File	Description
Conveyor System.ACD	Original Studio 5000 PLC program
PLC Ladder Logic.pdf	Complete 34-rung ladder logic documentation
PLC Workcell Final Report	Detailed technical project report
Conveyor_Demo.mov	Physical workcell demonstration

Skills Demonstrated

* Industrial Automation
* PLC Programming
* Control Systems Design
* Sensor and Actuator Integration
* Hardware and Software Integration
* Troubleshooting and Functional Testing
* Technical Documentation

Project Scope

The project focused on the upper conveyor sub-workcell. Programming, troubleshooting, and testing were completed with instructor guidance.

The original ACD file requires compatible Studio 5000 software. This project is intended for educational and portfolio demonstration purposes.

Academic Information

Developer: Zaria Dotson

University: University of Arkansas at Little Rock

Degree: Electronics and Computer Engineering Technology

Course: ECET 3308 — Robotics and Programmable Logic Controllers

Completed: November 2026
