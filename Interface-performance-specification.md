# Interface Performance Specifications
# Thresher
Sub Systems identified:
1.	Threshing unit
2.	Separating unit
3.	Mobility unit

|**_Threshing unit_**|Separating unit|Mobility unit|
|--------------|---------------|-------------|
|Material interaction|Yes|No|
|Data interaction|Yes|No|
|Spatial interaction|Yes|Yes|


|**_Separating unit_**|Threshing unit|Mobility unit|
|---------------|--------------|-------------|
|Material interaction|Yes|Yes|
|Data interaction|Yes|No|
|Spatial interaction|Yes|Yes|

|_**Mobility unit**_|Threshing unit|Separating unit| 
|---------------|--------------|-------------|
|Material interaction|No|Yes|
|Data interaction|No|No|
|Spatial interaction|Yes|Yes|


### Interface Performance Specifications (Threshing unit):

|Threshing unit|Separating unit|Mobility unit|
|---------------|--------------|-------------|
|Material interaction|Specifications: 1)Material:Threshed seeds        2) The threshed seeds along with chaff are sent for separation.|----|
|Data interaction|Specifications:1) After grain is sensed both motors should turn on.|----|
|Spatial interaction|Specifications:1) Degrees of freedom: 0           2) Seeds fall down under action of gravity.|Specifications:1) Degrees of freedom are 0.            2) Subsystems are connected to each other with no degrees of freedom.|

 ### Interface Performance Specifications (Separating unit):

|Separating unit |Threshing unit|Mobility unit|
|---|---|---|
|Material interaction|Specifications:1)Material:  Threshed seeds 2) The threshed seeds along with chaff are sent for separation.|Specifications:The separated seeds fall from separating unit into the base of mobility unit where they are collected.|
Data interaction|Specifications: 1) After grain is sensed both motors should turn on.|----|       
Spatial interaction|Specifications:1) Degrees of freedom: 0  2) Seeds fall down under action of gravity.|Specifications:1)  Degrees of freedom:1  (1 for linear to and fro motion of perforated plate.)   2) Sub systems are connected to each other with no other degrees of freedom apart from the mentioned.|


### Interface Performance Specifications (Mobility unit):
|Mobility unit|Threshing unit|Separating unit|
|---------------|--------------|-------------|
|Material interaction|----|The separated seeds fall from separating unit into the base of mobility unit where they are collected.|
Data interaction|----|----|
Spatial interaction|Specifications:1) Degrees of freedom are 0. 2) Subsystems are connected to each other with no degrees of freedom.|Specifications: 1)  Degrees of freedom: 1  (1 for linear to and fro motion of perforated plate.) 2) Sub systems are connected to each other with no other degrees of freedom apart from the mentioned.|



