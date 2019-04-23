## **Selected Design**

# Clustering of sub-functions and functions into subsystem in glass box
![Screenshot (20)](https://user-images.githubusercontent.com/47129079/56572611-0c4c1000-65dd-11e9-8027-abce918fb54a.png)

# Functional tree Vs Component hierarchy
## Functional tree
![Screenshot (13)](https://user-images.githubusercontent.com/47129079/56572475-c5f6b100-65dc-11e9-927e-1c817785f802.png)

## Component Hierarchy
![Screenshot (21)](https://user-images.githubusercontent.com/47129079/56572617-0e15d380-65dd-11e9-96fc-112b229d2a5f.png)




## Identified list of Subsystems:
Sl. No | Subsystem name |Team Member Name|
-------|----------------|----------------|
1.|User Interaction Unit|Nilay|
2.|Payload Handling Unit|Madhu and Madhura|
3.|Transportation Unit  |Nikhil|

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


