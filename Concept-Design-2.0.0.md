# **_Identified and Prioritized Objectives_** 🔍 
1. Package Safety
2. Battery Capacity
3. Speed
4. Portability

## **_Weightage Table_**   

Sl No.|Objectives|Weightage|
------|--------|---------|
1|Package Safety|9|
2|Battery Capacity|7|
3|Speed|5|
4|Portability|3|

### **_Conceptual design_**

### Design 1: 💡 

![20180908_000811](https://user-images.githubusercontent.com/42497552/45249517-2b907880-b33f-11e8-9401-261291fc9918.jpg)
* Four bar linkage.
* 3 Jaw gripper.
* Colour sensor.
* Bluetooth controlled.


### Design 2: 💡 
![img_20180908_104327](https://user-images.githubusercontent.com/42497276/45250622-ad3ed100-b354-11e8-9988-96af7647e4fe.jpg)

* MARV PLACING ROBOT .
* Plate Holder.
* IR Sensor.
* Joystick Controlled.


### Design 3: 💡 
![20180911_175525](https://user-images.githubusercontent.com/42497552/45360101-2efc5c00-b5ec-11e8-999b-d540d3c0b254.jpg)

* MARV Sorter 1.0
* Automatic Sorting System
* Colour sensor.
* Bluetooth & Arduino controlled.


### Design 4: 💡 
![20180908_000806](https://user-images.githubusercontent.com/42497552/45249462-55956b00-b33e-11e8-8340-4172b15a8eb2.jpg)

* Delta Robotic Arm.
* Needle Gripper.
* Colour sensor.
* Wifi Controlled.


# **_PUGH CHART_** : 📈 

Objectives|Design 1|Design 2|Design 3|Design 4|
----------|--------|--------|--------|--------|
Package Safety| + | Datum | - | + |
Battery Capacity| - | Datum| + | - |
Speed| - | Datum | + | + |
Portability| + + | Datum |-- | +|
+Score|15|0|12|17|
-Score|-12|0|-15|-7|
Total|3|0|-3|10|



### **_The best concept selected is :_** **_Design 4 🥇_**



Design Idea No.|Objective|Score Given|Justification|
---------------|---------|-----------|-------------|
 |1|Package Safety|+9|3 Claw gripper assures more safety to package||
 ||Battery Capacity|-7|Motor in this design will be needing a good amount of torque to execute all the functions properly||
 ||Speed|-5|More actions are done hence more time is consumed||
 ||Portability|+6|Due to turning base it is easily portable||
 ||||||
|2|Package Safety|0|Datum||
 ||Battery Capacity|0|Datum||
 ||Speed|0|Datum||
 ||Portability|0|Datum||
||||||
|3|Package Safety|-9|Design dosen't assures good package safety since there is direct sorting of parcels from height||
 ||Battery Capacity|+7|Due to direct sorting concept this design overcomes all the battery consumed in pick & place operations ||
 ||Speed|+5|Due to direct sorting concept this design overcomes all the time consumed in pick & place operations ||
 ||Portability|-6|Design is not easily portable due to complex materials like inbuilt conveyer system||
||||||
|4|Package Safety|+9|DELTA robotic arm assures proper safety of package||
 ||Battery Capacity|-7|Delta robotic arm consumes more battery as well as the motor needed to execute proper operation of concept will need a good amount of torque||
 ||Speed|+5|Due to high power of DELTA robot arm  process will be faster ||
 ||Portability|+3|The design is  easily portable||

### **_Clustering Of Subsystem_**
![screenshot 15](https://user-images.githubusercontent.com/42497552/45903729-50d5ba00-be08-11e8-8ecf-8e044fa6c0ce.png)


### **_Subsystems List_**
1) Bluetooth Unit.
2) Picking Unit.
3) Display Unit.
4) Placing Unit.

### **_INTERACTION BETWEEN SUBSYSTEMS_**
------------------------------------------
**1) BLUETOOTH UNIT.**

Bluetooth Unit||Picking unit|Display Unit|Placing Unit|
---------------|---------|-----------|-------------|-------------|
||MATERIAL|0|0|1|
||DATA|1|1|1|
||ENERGY|0|0|0|
||SPATIAL ARRANGEMENT|0|0|0|

### **JUSTIFICATION**
BLUETOOTH UNIT to PLACING UNIT ( MATERIAL )-Command is given by bluetooth to place the material.

BLUETOOTH UNIT to PICKING UNIT ( DATA )-Data is supplied to the robot by bluetooth for the action to pick the parcel.

BLUETOOTH UNIT to DISPLAY UNIT ( DATA )-Data is showed in a form of message through bluetooth that the parcel is picked.

BLUETOOTH UNIT to PLACING UNIT ( DATA )-Data is showed in a form of message through bluetooth that the parcel is placed.


**2) PICKING UNIT.**

Picking Unit||Bluetooth unit|Display Unit|Placing Unit|
---------------|---------|-----------|-------------|-------------|
||MATERIAL|0|0|1|
||DATA|1|1|1|
||ENERGY|0|0|0|
||SPATIAL ARRANGEMENT|0|0|0|

### **JUSTIFICATION**

PICKING UNIT to DISPLAY UNIT ( DATA )-Data is shown in the form of message through Bluetooth after picking the parcel.

PICKING UNIT to DISPLAY UNIT ( DATA )-Data is showed in a form of message through bluetooth that the parcel is placed.

**3) DISPLAY UNIT.**

 Display Unit||Bluetooth unit|Picking Unit|Placing Unit|
---------------|---------|-----------|-------------|-------------|
||MATERIAL|0|0|0|
||DATA|0|1|1|
||ENERGY|0|0|0|
||SPATIAL ARRANGEMENT|0|0|0|

### **JUSTIFICATION**

DISPLAY UNIT to PICKING UNIT ( DATA )-Data is shown in the form of message through Display after picking the parcel.

DISPLAY UNIT to PLACING UNIT ( DATA )-Data is showed in a form of message through Display that the parcel is placed.

**3) PLACING UNIT.**

 Placing Unit||Bluetooth unit|Picking Unit|Display Unit|
---------------|---------|-----------|-------------|-------------|
||MATERIAL|1|0|1|
||DATA|1|0|1|
||ENERGY|0|0|0|
||SPATIAL ARRANGEMENT|0|0|0|

### **JUSTIFICATION**

PLACING UNIT to BLUETOOTH UNIT ( DATA )-Data is sent to the bluetooth device after placing the parcel.

PLACING UNIT to DISPLAY UNIT ( DATA )-Data is showed in a form of message through Display that the parcel is placed.





