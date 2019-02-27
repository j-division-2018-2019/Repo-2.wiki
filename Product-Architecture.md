# Need Statement-Rope Walking Robot

## Below are the Identified and Prioritized objectives for Rope Walking Bot.
  1.Safety

  2.User friendly

  3.Cost Effective

  4.Compact

  5.Wireless

Objectives  |Weightage|
------------|---------|
Safety|9|
User Friendly|7|
Cost Effective|4|
Compact|3|
Wireless|2|

## PUGH CHART

Objectives|Weightage|DesignIdea 1|DesignIdea 2|DesignIdea 3|DesignIdea 4|
----------|---------|------------|------------|------------|------------|
Safety|9|+|+|0|Datum|
Userfriendly|7|-|0|0|Datum|
Cost Effective|4|--|0|-|Datum|
Compact|3|--|0|0|Datum|
Wireless|2|0|0|0|Datum
+Score||9|9|0|0|
-Score||-21|0|-4|0|
Total||-12|9|-4|0|

## The Best Concept Design selected is Design-2

Design Idea No|Objective|Score Given|Justification|
--------------|---------|-----------|-------------|
||Safety|+|As the worm mechanism involved in design idea 1 is more safer than the wheel mechanism on the rope of datum |
||User Friendly|-|To place the design idea 1 on the rope  is more tedious and time consuming than the datum|
|1|Cost Effective|--|The components required in design idea 1 are expensive than the corresponding  components in datum|
||Compact|-|Design idea 1 is considerably bigger than datum|
||Wireless|0|It has the same radio module which is also used in datum|
||Safety|+|As the scissor mechanism involved in design idea 2 is more safer than the wheel mechanism on rope of datum |
||User Friendly|0|Both the devices require similar amount of effort to mount robot on the rope|
|2|Cost Effective|0|The cost to build design idea 2 is very close to the cost required to build the datum|
||Compact|0|Both the design ideas nearly have the same dimensions|
||Wireless|0|As It has the same radio module which is also used in datum|
||Safety|0|The mechanism involved in design idea 3 and the wheel mechanism on the rope in datum are equally safe|
||User Friendly|0|Both the devices require similar amount of effort to mount robot on the rope|
|3|Cost Effective|_|The cost to build design idea 3 is higher than the cost required to build the datum|
||Compact|0|Both the design ideas nearly have the same dimensions|
||Wireless|0|As It has the same radio module which also used in  datum|

## **Selected Design**

# Clustering of sub-functions and functions into subsystem in glass box
![screenshot 88](https://user-images.githubusercontent.com/47129079/53478283-755f4d80-3a9c-11e9-937e-7eaf320d4da9.png)

# Functional tree Vs Component hierarchy
## Functional tree
![screenshot 87](https://user-images.githubusercontent.com/47129079/53478286-77291100-3a9c-11e9-80a3-4b723739bd67.png)

## Component Hierarchy

![screenshot 92](https://user-images.githubusercontent.com/47129079/53483217-09361700-3aa7-11e9-845b-44877a1038c8.png)



## Identified list of Subsystems:
Sl. No | Subsystem name |
-------|----------------|
1.|User Interaction Unit|
2.|Payload Handling Unit|
3.|transportation Unit |

## System Interaction details table
# SUB-SYSTEM-01

table|sub-system-02|sub-system-03|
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

table|sub-system-01|sub-system-03|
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


table|sub-system-01|sub-system-02|
-----|-------------|-------------|
Energy Interaction|No|No|
Data Interaction|Yes|No|
Material Interaction|No|No|
Spatial Interaction|No|Yes|


Explanation:
Between User interaction unit and payload handling unit and transportation unit we observe:
1.	Data flows (i.e., corresponding output which is the real time tracking info) from transportation unit to user interaction unit.
2.	Both the transportation unit and payload interaction units are interconnected and hence spatial interaction is observed.


