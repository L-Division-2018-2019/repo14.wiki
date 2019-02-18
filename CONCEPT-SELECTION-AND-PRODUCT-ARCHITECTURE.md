# Weights assigned to prioritized objectives

|**Objectives** |**Weightage**|
|---------|-----------|
|Safety|9|
|Easy to use|8|
|Portability|5|
|Use of standard parts|7|
|Cost|9|

# PUGH Chart
|Objectives |Weightages |Design Idea 1| Design idea 2| Design Idea 3| Design Idea 4|
|-----------|----------|--------|--------|-------|---------|
|Safety|9|Datum| -| --| +|
|Easy to use|8| Datum| -| -| -|
|Portability|5| Datum| +| -| --|
|Use of standard parts|7| Datum|0| +| +|
|Cost|9| Datum| +| -| -|
|+Score||0|14|7|16| 
|-Score||0|17|40|27|
|Total||0|-3|-33|-11|
# Justification of PUGH Chart
## Design idea 1:
|Objectives|Score|Justification|
|----------|---------|-----------|
|Safety|Datum|All parts are enclosed in well structured body|
|Easy to use|Datum|It is automated and gear systemed|
|Portability|Datum|It is movable|
|Use of standard parts|Datum| The Arduino and motor are easily available|
|Cost|Datum|It is feasible| 

## Design idea 2:
|Objectives|Score|Justification|
|--------|-----------|---------------|
|Safety|-9|It uses trimmer and need to be handled carefully|
|Easy to use|-8|Paper should be placed manually|
|Portability| 5|It is movable since the paper feeding stand is not used|
|Use of standard parts|0|It is same as datum|
|Cost| 9|More feasible than datum|

## Design idea 3:
|Objectives|Score|Justification|
|--------|-----------|---------------|
|Safety|-18|Since laser should be handled more carefully than datum|
|Easy to use| -8| Laser light is not that easy to handle|
|Portability| -5|It is wireless|
|Use of standard parts|  7|Since laser light is used to cut the paper there is no need to replace|
|Cost| -9|Cost is more compared to datum|

## Design idea 4:
|Objectives|Score|Justification|
|--------|-----------|---------------|
|Safety|  9|No electricity is required|
|Easy to use| -8|It is handled manually|
|Portability|-10|It is not moveable because parts are heavy|
|Use of standard parts| 7|Parts are easily available|
|Cost| -5|It costs more than datum|

# Selected Design:
The Design Selected is Design Idea 1.
























![](https://user-images.githubusercontent.com/46925674/52915311-54f2fe80-32f8-11e9-9814-d29195e1b1f0.PNG)

## Identified  Sub Systems List.
|**Sl.no**|**sub System name**|
|---------|----------|
|1|Availability of paper checking system|
|2|Material and data accepting system|
|3|Movement of the paper|
|4|cutting of the paper,system|


## Component hierarchy.

![](https://user-images.githubusercontent.com/46925674/52935525-a98d8c80-337f-11e9-81e8-150d9111c44a.PNG)


 

# System Interaction Table

   ## Paper availability checking system
|   |Material and data accepting system | Movement of the paper| Paper cutting system|
|-----|-----|-----|-----|
|Energy Interaction| No  |  No  |  Yes   |
|Data Interaction|   Yes  |  No  |  No   |
|Material Interaction| Yes  | Yes  | No   |
|Spatial Interaction|No | No| No|

 
  ##  Material and data accepting system
|   | Paper availability checking system| Movement of the paper| Paper cutting system|
|----|----|-----|----|
|Energy Interaction| No | No  | No  | 
|Data Interaction| No | Yes | Yes |
|Material Interaction| Yes | Yes| Yes|
|Spatial Interaction| No| No| No|


##  Movement of the paper
|   | Paper availability checking system| Material and data accepting system | Paper cutting system|
|----|----|-----|----|
|Energy Interaction| No  | No  |  Yes | 
|Data Interaction| Yes | No | Yes |
|Material Interaction| Yes | No| Yes|
|Spatial Interaction| No| No| No|


##  Paper cutting system
|   | Paper availability checking system| Material and data accepting system | Movement of the paper|
|----|----|-----|----|
|Energy Interaction| Yes|  No | Yes | 
|Data Interaction| No|Yes  | Yes |
|Material Interaction| No | Yes| Yes|
|Spatial Interaction| No| No| No|

  






 