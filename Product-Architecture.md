## Identified and prioritised objectives

1. Safety
1. User Friendly
1. Affordable
1. Attractive

## 1. Assigning weights to the objectives

|Objective|Weightage|
|----------------|--|
|Safety|10|
|User friendly|8|
|Affordable|7|
|Attractive|5|

## 2. PUGH Chart

|Objective|Weightage|Design 1|Design 2|Design 3|Design 4|
|-------------|--|--|--|--|--|
|Safety|10|Datum|+|-|--|
|User Friendly|8|Datum|++|+|+|
|Affordable|7|Datum|+|-|-|
|Attractive|5|Datum|-|+|+|
|+Score|||34|13|13|
|-Score|||5|17|27|
|TOTAL||0|29|-4|-14|

## 3. Justifications

|Design No.|Objective|Score Given|Justification|
|-|------------|--|------------------------------------------------------------------------------------|
|2|Safety|+|Motor is placed in between, less chances of hand reaching the motor|
||User Friendly|++|Simple loading and unloading of carved candle and waste wax|
||Affordable|+|Use of standard parts like gears and plastic tray|
||Attractive|-|Exposed gears and use of plastic material, less attractive|
|3|Safety|-|Motor is exposed|
||User Friendly|+|Less manual work needed|
||Affordable|-|Use of metal sliders and rotating surface|
||Attractive|+|Machine looks neat because of sliders|
|4|Safety|--|Motor blade is exposed and easily reachable to hand|
||User Friendly|+|Easy loading and unloading of carved candle|
||Affordable|-|Use of sliders and metal parts|
||Attractive|+|Simple and compact|

## 4. Selected Design is 2.

![](https://github.com/G-division-2019-2020-odd/Repo-14/blob/master/Design%202%20final.jpg)

## 5. Clustering of Sub-functions and functions to sub-systems in functional tree.

![](https://github.com/G-division-2019-2020-odd/Repo-14/blob/master/Clustering%20of%20subsystems.PNG)

## 6. Identified list of subsystems

|Sr No.|Sub system name|
|--|------------------|
|1.|Indication|
|2.|Placing|
|3.|Storing|
|4.|Carving|

## 7. System interaction details

### INDICATION UNIT

|Interactions|Placing|Storage|Carving|
|--------------------|---------------|----------------------|--------------------|
|Energy Interaction|no|no|no|
|Data Interaction|yes|no|no|
|Material Interaction|no|no|no|
|Spatial Interaction|no|no|no|

* Data is shared only with detection unit

### PLACING UNIT

|Interactions|Indication|Storage|Carving|
|--------------------|---------------|----------------------|--------------------|
|Energy Interaction|no|no|no|
|Data Interaction|yes|yes|yes|
|Material Interaction|no|no|no|
|Spatial Interaction|no|no|no|

* Data is shared with Indication unit
* Data is shared with Storage unit
* Data is also exchanged with the carving unit

### STORAGE UNIT

|Interactions|Indication|Placing|Carving|
|--------------------|---------------|----------------------|--------------------|
|Energy Interaction|no|no|no|
|Data Interaction|no|yes|no|
|Material Interaction|no|no|yes|
|Spatial Interaction|no|no|yes|

* Data is shared with placing unit only
* Spatial interaction with the carving unit

### CARVING UNIT

|Interactions|Indication|Placing|Storage|
|--------------------|---------------|----------------------|--------------------|
|Energy Interaction|yes|yes|yes|
|Data Interaction|no|yes|no|
|Material Interaction|no|yes|yes|
|Spatial Interaction|no|no|yes|

* Power is first supplied to Carving unit and through the carving unit to all other subsytems
* Data is shared with Placing unit
* Material adjusted by placing unit is held in storage unit for carving
* Storage unit and Carving unit have spatial interaction