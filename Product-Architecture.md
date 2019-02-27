## **Selected Design**

# Clustering of sub-functions and functions into subsystem in glass box
![screenshot 88](https://user-images.githubusercontent.com/47129079/53478283-755f4d80-3a9c-11e9-937e-7eaf320d4da9.png)

# Functional tree Vs Component hierarchy
## Functional tree
![screenshot 87](https://user-images.githubusercontent.com/47129079/53478286-77291100-3a9c-11e9-80a3-4b723739bd67.png)

## Component Hierarchy

![screenshot 93](https://user-images.githubusercontent.com/47129079/53486730-8d8c9800-3aaf-11e9-91a4-799a1ab34b2f.png)




## Identified list of Subsystems:
Sl. No | Subsystem name |Team Member Name|
-------|----------------|----------------|
1.|User Interaction Unit||
2.|Payload Handling Unit||
3.|Transportation Unit  ||

## System Interaction details table
# SUB-SYSTEM-01

table|Sub-system-02|Sub-system-03|
-----|-------------|-------------|
Energy Interaction|No|No|
Data Interaction|Yes|Yes|
Material Interaction|No|No|
Spatial Interaction|No|No|

Explanation:
Between User interaction unit and payload handling unit and transportation unit we observe:
1.	Data flows (i.e., user inputs for load detection) from user interaction unit to payload handling unit.
2.	Data flows (i.e., inputs given by the user for locomotion) from user interaction unit to transportation unit.


# SUB-SYSTEM-02

table|Sub-system-01|Sub-system-03|
-----|-------------|-------------|
Energy Interaction|No|No|
Data Interaction|Yes|No|
Material Interaction|No|No|
Spatial Interaction|No|Yes|


Explanation:
Between User interaction unit and payload handling unit and transportation unit we observe:
1.	Data flows (i.e., output of payload carriage) from payload handling unit to user interaction unit.
2.	Both the transportation unit and payload interaction units are interconnected and hence spatial interaction is observed.




# SUB-SYSTEM-03


table|Sub-system-01|Sub-system-02|
-----|-------------|-------------|
Energy Interaction|No|No|
Data Interaction|Yes|No|
Material Interaction|No|No|
Spatial Interaction|No|Yes|


Explanation:
Between User interaction unit and payload handling unit and transportation unit we observe:
1.	Data flows (i.e., corresponding output which is the real time tracking info) from transportation unit to user interaction unit.
2.	Both the transportation unit and payload interaction units are interconnected and hence spatial interaction is observed.


