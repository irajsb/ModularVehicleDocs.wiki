- First we need to create a new blueprint class with Pawn parent !  
![](https://github.com/irajsb/ModularVehicleDocs/blob/master/Images/PawnCreate.png)  


- Then we need to add root mesh component (SM and SK supported):  
![](https://github.com/irajsb/ModularVehicleDocs/blob/master/Images/ReplaceRoot.png)


- Then we need to add wheels and place them in their correct position (Static mesh ,Skeletal ,No visual ):  
![](https://github.com/irajsb/ModularVehicleDocs/blob/master/Images/PlacingWheel.png)
Note: I recommend wheels root to be higher than lowest point of vehicle collision (if you need it to be lower then you can offset trace start using trace offset variable ) .


- Then we need to add a modular movement component:  
 ![](https://github.com/irajsb/ModularVehicleDocs/blob/master/Images/AddingMovementComponent.png)


---
---
# Data assets 
- In this plugin we handle data using data assets (to be re-used  in similar vehicles and to replace them safely in runtime ) .Each vehicle needs one data asset for engine  and one for each wheel type (like steer wheel and drive wheel).  
Note : Each Data asset is around 2kb .  
Create data assets from `ModularVehicleData` and `ModularVehicleWheelData` .  
![](https://github.com/irajsb/ModularVehicleDocs/blob/master/Images/CreatingDataAssets.png)

- We can select Movement Component in BP and set its data :   
![](https://github.com/irajsb/ModularVehicleDocs/blob/master/Images/SettingDataOnMovementComponent.png)  

- We can Select each wheel and set its data :  
![](https://github.com/irajsb/ModularVehicleDocs/blob/master/Images/SettingDataOnWheel.png)



