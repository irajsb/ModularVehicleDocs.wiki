## Suspension Length  
Trace length from trace start location (which is equal to Initial wheel component location + trace offset).  
![](https://github.com/irajsb/ModularVehicleDocs/blob/master/ImageWheelData/SuspLen.png)
  

## Wheel Radius:
Wheel radius in CM .  
![](https://github.com/irajsb/ModularVehicleDocs/blob/master/ImageWheelData/WheelRadius.png)

## Wheel Width:
Wheel Width in CM .  
![](https://github.com/irajsb/ModularVehicleDocs/blob/master/ImageWheelData/Width.png)  


## Stiffness:
Force that suspension applies to the body , If Spring is too much stiff vehicle will bounce off the small obstacles .

## Longitudinal Friction : 
Friction to apply in direction that wheel is facing .

## Lateral Friction : 
Friction to apply in direction perpendicular to direction that wheel is facing . 
![Green is Longitudinal blue is Lateral ](https://github.com/irajsb/ModularVehicleDocs/blob/master/ImageWheelData/Frictions.png)   
`Green is Longitudinal blue is Lateral`  

## Side slip modifier : 
Amount to reduce friction  when wheel is locked or is slipping .

## Trace start offset : 
Amount that we offset the trace from trace start .

## Apply Drive Force : 
Should we apply drive force to this wheel ? RPM is calculated by rev speed of drive wheels .

## (Optional) Anim Speed : 
Should we interpolate wheel location  ? (0 to disable )

## Suspension Curve : 
How much of stiffness we apply (0-1 multiplier ) Relative to wheel compression (by default its a straight line from (0,0 ) to (1,1) and for most use cases its going to work like a charm ).

## Steering Wheel : 
Should this wheel steer ? 

## Steering Max Angle : 
How much should wheel rotate ?

## Steering Multiplier : 
Multiply steering angle by this value. in this image a multiplier of -1 was applied to back wheels.  
![](https://github.com/irajsb/ModularVehicleDocs/blob/master/ImageWheelData/SteerMultiplier.png)

## Affected by Handbrake 
Should this wheel receive hand brake input?

## Brake torque : 
The amount of torque to apply when braking .

## ABS Enabled : 
Prevents wheels from locking caused by brakes .

## Traction Control : 
Disables vehicle sliding .

