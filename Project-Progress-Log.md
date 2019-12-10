
## 12/10

Artem updated the code for the second cube making the transitions smoother and adding another mode

## 12/08

Niko and Lance build the charging station and the physical shell for the second prototype for the cube

## 12/05 

#### Lance has assembled the complete cube prototype and added screws on the top so the team can access the PCB if needed

![complete prototype](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/complete_prototype/LED_Cube_complete_prototype.jpg)


## 12/02

#### Lance added the charging board and tested if charging works and illumination meets the specs

![Testing Illumination](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/testing_illumination/test_luminocity.jpg)

![testing brightness](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/testing_illumination/test_brightness.jpg)

![testing charging](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/testing_illumination/test_charging.jpg)

![Charging](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/testing_illumination/test_chargind_station.jpg)

![Testing Charging Station](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/testing_illumination/testing_charging_station.jpg)


## 12/01

#### Testing, debugging and demo the prototype

[![](http://img.youtube.com/vi/yezlJfn4cEg/0.jpg)](http://www.youtube.com/watch?v=yezlJfn4cEg "")

##### Testing if the board fits in the cube

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/testing_illumination/PCB_in_cube.jpg)

## 11/29

The components have been soldered on the PCB using unit testing and integration testing

## 11/28

#### Ignacio picks up the PCBs!!!

![](https://github.com/nnikolov3/ECE411/blob/master/Orders%20and%20BOM/Image%20from%20iOS.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Orders%20and%20BOM/PCB_arrived1.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Orders%20and%20BOM/PCB_arrived2.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Orders%20and%20BOM/PCB_arrived3.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Orders%20and%20BOM/PCB_arrived4.jpg)

## 11/21

- Lance created a prototype for the charging part of the charging doc

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/cube_doc_charging_station/20191121_145031.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/cube_doc_charging_station/20191121_145051.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/cube_doc_charging_station/20191121_145219.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/cube_doc_charging_station/20191121_145727.jpg)


![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/cube_doc_charging_station/20191121_145737.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/cube_doc_charging_station/20191121_151313.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/cube_doc_charging_station/20191121_151328.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/cube_doc_charging_station/20191121_152026.jpg)

## 11/19

**Print charge stand and fit prototype cube**

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/20191119_073540.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/20191119_073626.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Layout%20and%20Schematics/charge%20stand%20bottom%20view.png)

![](https://github.com/nnikolov3/ECE411/blob/master/Layout%20and%20Schematics/charge%20stand%20top%20view.png)

- Update charging form to wireless power transfer

## 11/17

- Fit physical components to PCB diagram

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/Image%20from%20iOS.jpg)

**Board**

![](https://github.com/nnikolov3/ECE411/blob/master/Layout%20and%20Schematics/Schematics/ECE_411_project_3d_back.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Layout%20and%20Schematics/Schematics/ECE_411_project_3d_front.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Layout%20and%20Schematics/Schematics/ECE_411_project_B.png)

Meeting Notes:
- Artem gave update on software (noise and debounce) desoldered booster/regulator boards, laid out physical components on PCB diagram to verify spacing and develop process algorithm for construction,
- Ignacio has PCB test plan in his head, Andrews homework is taken care of (just be available to support Ignacio with any questions that come up), 
- Faust homework is 5 parts and will be broken up alphabetically by last name and we will all contribute to the 5th part.  
- Homework order: Lance does Draw a UML physical view of entire system, Artem writes a UML class diagram, Ignacio writes a UML case description, Niko writes a UML activity or interaction view, we all contribute to writing the specification for the HTTP GET.

## 11/10

Discussed during the meeting:
- BOM
- Charging pins
- Started the physical prototype of the cube

### System Design and Functional Decomposition

Level 0:
- Draw  a rectangle
- Module : Light Cube
- Inputs: Power 5V DC, User Motion Control:variable
- Outputs: LED with 5V peak
- Functionality: Use functionality from PDS
- Check datasheet for LED

Level 1:
1. Power Supply + arrow for Power
2. Draw a big box
3. Draw each component

#### LED State Diagram transitioning to Mode 1 and Mode 2

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/meeting_11_10/IMG_20191110_115041.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/meeting_11_10/led_state_diagram_1.jpg)

#### LED Mode 1 State Diagram:

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/meeting_11_10/led_mode_1_state_diagram.jpg)

#### Gyro Sensor Level 0:

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/meeting_11_10/guro_level_0.jpg)

#### Artem designing Level 1 for Power Supply and explaining how it works

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/meeting_11_10/artem_battery_supply_4.jpg)

#### Artem designing Level 1 for Power Supply

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/meeting_11_10/artem_battery_supply_3.jpg)

#### Artem designing Level 1 for Power Supply

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/meeting_11_10/artem_battery_supply_2.jpg)

#### Artem designing Level 0 for Power Supply

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/meeting_11_10/artem_battery_supply_design.jpg)

#### Final Diagram for Level 1

![Design for Level 1:](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/meeting_11_10/final_light_cube_level_1.jpg)

#### Artem designing Level 1 for the practicum project
![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/meeting_11_10/light_cube_level_0_development.jpg)

#### Level 1:

![Level 1:](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/meeting_11_10/light_cube_level_0.jpg)


## 11/09
3D design for the charging station

![3D design version 1](https://github.com/nnikolov3/ECE411/blob/master/Schematics/cube%20charging%20station.png)



## 11/07
- The team finalized the Gantt Chart and completed Load-leveling

![](https://github.com/nnikolov3/ECE411/blob/master/Project_management/project%20plan%20rev3.PNG)

## 11/04
ME drawing and BOM submitted

![Mechanics BOM](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/20191105_185958.jpg)

## 11/04

Weekly Meeting notes:
- Add probe points on the PCB 
   - We want to know it it sends to LEDs and receives from LEDs
- Switch capacitors, use through-hole
- Order parts
- Plan for through-hole for the 0.1u capacitors
- Discussed how we are going to get the rest of capacitors
- Add a description for parts
- Went over BOM
- We need to send the gerbert file to oshpark
- The team has more midterm 
   -2 More Midterms Artem
  - 2 More Midterms Ignacio
  - 1 More Niko
- PCB
    Add through-holes
    Add zero ohm resistors
    Add contact pads for reset
    Print gerbert 
- Went through the layout checklist
- Getting rid of a pin and adding a trace for the interrupt 
- Artem created the Gantt Chart

#### Artem Discussing Gantt Chart


![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/gantt_chart.jpg)

- Discussed the Gant Chart
  - Load leveling - 
  - Resource Balancing - 

## 10/30
Preliminary cube ME drawing done
Prototype cube built to validate dimensions

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/20191030_160852.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/20191030_160920.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/20191030_161455.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/20191030_161500.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/20191030_161508.jpg)


## 10/27

**Preliminary Schematic**

![Preliminary Schematic](https://github.com/nnikolov3/ECE411/blob/master/Schematics/ECE_411_project.png)

**Pictures and videos from the meeting**:

[![](http://img.youtube.com/vi/5itZZe5h_P4/0.jpg)](http://www.youtube.com/watch?v=5itZZe5h_P4 "")

Video 1: _Demo using the ATmega328p after loading the bootloader using gyroscope and LEDs_




[![](http://img.youtube.com/vi/3JxsdiwM4KE/0.jpg)](http://www.youtube.com/watch?v=3JxsdiwM4KE "")

Picture 2: _Demo using the ATmega328p_



[![](http://img.youtube.com/vi/b6f5B4uoF5c/0.jpg)](http://www.youtube.com/watch?v=b6f5B4uoF5c "")

Picture 3: _Initial run after loading the bootloader to the ATmega328p_


![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/IMG_20191027_100446.jpg)
Picture 1: _Burning the bootloader from another Arduino_


![Components Placement](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/ECE_411_project.jpg)
Picture 2: _Components placement_


![Pin layout](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/IMG_20191027_115636.jpg)
Picture 3:_Pin Layout_

- Today we had our week 4 Weekly Meeting
- Artem started burning the bootloader on the ATmega328P
- Ignacio is done with the preliminary schematic
- Lance is reviewing the design for schematic and developing the housing for the PCB in the cube
- Niko is doing the HW and will work on the algorithm for LED
- Last week progress has agreed to be good and ahead

TODO for the following week:

  - Agree on components
  - Microcontrollers are ordered
  - Order gyroscopes
  - Mechanical Design 
  - How to secure PCB, charge board and battery
  - How the component placement on PCB
  - Opaque Acrylic 
  - Layout for the board - Ignacio
  - Mechanical Parts - Lance - drawing
  - Organize components - Artem
  - Homework
 

## 10/24 

- Updated the PDS page in Wiki
- The team discussed details about integrating the charger on the board
- The team made changes​ to the LED datasheet
- Weekly Meeting Agenda was created
- Update to mechanical design to remove charge stand feature and convert to charge port on cube
- Getting ready for the preliminary schematic
- Sunday meeting was set

## 10/23

- The main focus for the past few days is writing the PDS
- Defined what DC to DC booster to use
- Defined what voltage regulator to use
- Reviewed and created the block diagram
- Submitted homework
- Using extensively Slack to coordinate and organize
- Artem made an order from Digikey for microcontrollers
- Ignacio has been actively reviewing the block diagram and working on schematic
- Lance was working on the block diagram
- Niko was trolling 

**To DO**:

- Update meeting agenda
- Update tasks
- Update budget

## 10/21

- Artem tested the life of the battery by leaving the LEDs operating for more than four hours.
He proved that the battery can supply enough power to keep the device operating for long hours.
- Lance created a draft for the Cube:

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/20191021_190228.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/20191021_190235.jpg)

## 10/20
* Weekly meeting 

- Defined Week 4 deliverables
- Discussed Homework 2 and 3
- Discussed Design specs
- Artem tested gyroscope sensor and lights
- Established a project timeline
- Lance and Ignacio are responsible for the preliminary schematic
- Nikolay and Artem are responsible for LED and gyro controller 

Notes:

- Need to decide if we need the capacitive sensor
- Need to decide if we will keep the battery supply
- Put reminders on Google Calendar

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/IMG_20191020_131826.jpg)

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/IMG_20191020_131809.jpg)

## 10/17

* Ignacio completed the homework 2 and it waits to be reviewed from the team
* Need to create the Product Design Specification by next Thursday
* Introduction to EAGLE - Saturday 9:00 am - 12:00


## 10/16

Artem Running 60 LED + Arduino off the one 3.7v battery

![](https://github.com/nnikolov3/ECE411/blob/master/Pictures_and_Videos/img_20191016_092339-2.jpg)


## 10/15

**To do**
1. Block Diagram for Project
2. Write High Level Algorithm and Diagram for the LEDS and gyroscope
3. Start prototyping and blink an LED ON/OFF
4. Start thinking about the electrical part and schematic. PCBs? 
5. Update Wiki - Homework - Diagram

  - Create a google docs

6. Update Project Tasks for next week
7. Install any software we might need
8. Need to get more batteries 3.7 Lithium-Ion probably - Artem & Lance
9. What money has been spent? Everyone should put down what has been purchased and share the cost and document the cost.
10. Decide the LED sequence - to determine the power consumption


**Done**

1. In-depth review - Ignacio
2. Gyroscope - Bought a Gyro (https://www.amazon.com/gp/product/B008BOPN40/ref=ppx_yo_dt_b_asin_title_o00_s02?ie=UTF8&psc=1) - Artem
3. LEDs - WS2812b (https://www.amazon.com/gp/product/B01CDTED80/ref=ppx_od_dt_b_asin_title_s00?ie=UTF8&psc=1) - Artem
4. Power and battery - 2100 mAh, 3.7v, Samsung Batteries + battery charger
(https://www.amazon.com/gp/product/B01DRT4PWY/ref=ppx_yo_dt_b_asin_title_o00_s01?ie=UTF8&psc=1) - Artem

**Notes**

* Use Arduino for prototyping the project
* Team agrees on the ​project - Light Cube
* [-] Touch sensor - I didn't buy a touch sensor - Artem
* Changed planned MP from ATMega32U to ATmega 328p - Should be much easier to implement since we already have an Arduino board for prototyping.

## 10/12

**Meeting Summary**

* Defined the three main projects:
    1. Alarm Clock using ATmega32 Microcontroller
    2. 0-25V Digital Voltmeter using AVR Microcontroller
    3. LED light cube using capacitive touch and potentially gyroscope

 The candidate for the Practicum project is #3

* Wiki is going to be in GitHub
* Use the GitHub Project to organize our project
* Reviewed the practicum project specs
* Discussed high-level structure for hardware and software
- Review Requirements
	- One sensor
		- Capacitive sensor
		- Gyrcoscope
	- Actuators
		- LED
	- Processing 
		- ATMega328-PU
	- Two or more layer PCB
		- Two layer
		- 4 PCBs
	- Documentation
		- GitHub; Wiki
	- Project Concept
		- Pleasing light source
		- Good Christmas present
		- Touch to turn on, different sequence of touch creates different sequence
		- Add a gyroscope

 Software 
		- Suggestion - LEDs will work as a Moore FSM
**TO DO**:
1. Artem - Gyroscope and Touchsensor and LEDs WS2812 - Thursday some information
2. Lance - Batteries and power - Thursday 
3. Ignacio - In-depth view of the project, LEDs - Thursday 
4. Niko - Wiki, Review datasheet for Microcontroller, cut some acrylic EPL - Thursday 
5. Homework - By Monday night
6. Slack on phone - Today 
7. Start prototyping with breadboard - By next Weekend 
**Challenges**: 
- Power 
- What LEDs to use

**Notes**: