### **_Clustering Of Subsystem_**
![screenshot 16](https://user-images.githubusercontent.com/42497552/46188036-6c5b2c00-c304-11e8-89e8-88eab9420fd8.png)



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

DELTA ROBOT'S BODY to Jaw Gripper ( MATERIAL )-The parcel is held by the jaw and the delta arm holds the jaw.

DELTA ROBOT'S BODY to Conveyor Belt ( MATERIAL )-The parcel is picked up from conveyor belt by the help of delta arm and the jaw gripper hence there is flow of material.

DELTA ROBOT'S BODY to Jaw Gripper ( DATA )-When the parcel is held by the jaw gripper there are sensors which sense and send the signal to the body of the delta robot.

DELTA ROBOT'S BODY to Controlling and Interfacing ( DATA )-When the parcel is detected it has to be placed in the specific box hence there is the role of controlling and interfacing unit.

**3) CONTROLLING and INTERFACING.**

 CONTROLLING and INTERFACING||Jaw Gripper|Delta Robot's Body|Conveyor Belt|
---------------|---------|-----------|-------------|-------------|
||MATERIAL|0|0|0|
||DATA|1|1|0|
||ENERGY|0|0|0|
||SPATIAL ARRANGEMENT|0|0|0|

### **JUSTIFICATION**

CONTROLLING and INTERFACING UNIT to JAW GRIPPER ( DATA )-The data is sent to the jaw gripper to detect, hold and drop the parcel whenever the user sends the input.

CONTROLLING and INTERFACING UNIT to DELTA ROBOT'S BODY ( DATA )-The data is sent to the body of the robot to move and pick and place the parcel as the user wants.

**4) CONVEYOR BELT.**

CONVEYOR BELT||Jaw Gripper|Delta Robot's Body|Controlling and Interfacing|
---------------|---------|-----------|-------------|-------------|
||MATERIAL|1|1|0|
||DATA|0|0|0|
||ENERGY|0|0|0|
||SPATIAL ARRANGEMENT|0|0|0|

### **JUSTIFICATION**

CONVEYOR BELT to JAW GRIPPER (  MATERIAL )-The parcel is picked up by jaw gripper from the conveyor belt.

CONVEYOR BELT to DELTA ROBOT'S BODY (  MATERIAL )-The parcel is held by the delta robotic arm which has been picked up from the conveyor belt.

Sprint 2:-

It was about actual picking and placing of the parcel. It is done by the suction pump. We have taken a air pump which is used to fill air in the car tyres. by reversing the mechanism we made it to create a vacccum. By placing of that vaccum near a suction cup we are able to pick the object and we can control the working of the pump by connecting it to a relay.