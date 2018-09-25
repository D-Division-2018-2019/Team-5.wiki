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