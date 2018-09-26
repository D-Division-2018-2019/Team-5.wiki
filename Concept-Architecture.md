### **_Clustering Of Subsystem_**
![screenshot 15](https://user-images.githubusercontent.com/42497552/45903729-50d5ba00-be08-11e8-8ecf-8e044fa6c0ce.png)


### **_Subsystems List_**
1) Jaw Gripper.
2) Delta Robot Body.
3) Controlling and Interfacing.
4) Conveyor Belt.

### **_INTERACTION BETWEEN SUBSYSTEMS_**
------------------------------------------
**1) JAW GRIPPER.**

JAW GRIPPER||Delta Robot's Body|Controlling and Interfacing |Conveyor Belt|
---------------|---------|-----------|-------------|----------|
||MATERIAL|1|0|1|
||DATA|0|1|0|
||ENERGY|0|0|0|
||SPATIAL ARRANGEMENT|0|0|0|

### **JUSTIFICATION**
JAW GRIPPER to DELTA ROBOT'S BODY ( MATERIAL )-The jaw is attached to the body of the robot hence when the jaw picks up the parcel the parcel is has a connection with the robot's body.

JAW GRIPPER to Conveyor Belt ( MATERIAL )-The conveyor belt draws the parcel and the jaw picks up the parcel from the belt hence there is transfer of material there.

JAW GRIPPER to Controlling and Interfacing ( DATA )-Data is supplied to the jaw gripper from the controlling and the interfacing unit to sense the parcel hold it and finally place it.


**2)DELTA ROBOT'S BODY.**

DELTA ROBOT'S BODY||Jaw Gripper|Controlling and Interfacing |Conveyor Belt|
---------------|---------|-----------|-------------|-------------|
||MATERIAL|1|0|1|
||DATA|1|1|0|
||ENERGY|0|0|0|
||SPATIAL ARRANGEMENT|0|0|0|

### **JUSTIFICATION**

DELTA ROBOT'S BODY to Jaw Gripper ( DATA )-when the parcel is held by the jaw gripper there are sensors which sense and send the signal to the body of the delta robot.

DELTA ROBOT'S BODY to Controlling and Interfacing ( DATA )-When the parcel is detected it has to be placed in the specific box hence there is the role of controlling and interfacing unit.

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

**4) PLACING UNIT.**

 Placing Unit||Bluetooth unit|Picking Unit|Display Unit|
---------------|---------|-----------|-------------|-------------|
||MATERIAL|1|0|1|
||DATA|1|0|1|
||ENERGY|0|0|0|
||SPATIAL ARRANGEMENT|0|0|0|

### **JUSTIFICATION**

PLACING UNIT to BLUETOOTH UNIT ( DATA )-Data is sent to the bluetooth device after placing the parcel.

PLACING UNIT to DISPLAY UNIT ( DATA )-Data is showed in a form of message through Display that the parcel is placed.