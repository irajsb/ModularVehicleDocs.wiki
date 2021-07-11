## Constant Torque 
Constant torque for arcade vehicles . curve will be ignored if this is not equal to zero.
## Engine Torque 
Torque output of vehicle engine for a given RPM (Must drop to zero at max RPM )
## Zero RPM When Shifting 
Drops RPM to zero when shifting .
## Idle RPM
Minimum rpm that engine can run
## Max RPM 
Minimum RPM that engine can run
## Transmission efficiency
Will be used to calculate torque , you can tweak gearbox behavior without changing all gears   
` TransmissionOutputTorque=CurrentGearRatio* TransmissionEfficiency*EngineTorque`
## Differential Ratio 
Will be used to calculate RPM (can be used to make vehicle reach certain RPM at a lower or higher speed ):  ` CurrentRpm=GearRatio*DifferentialRatio*WheelRPM`  
## Gear Change Time 
Minimum time to change gears .

## Gears: 
### each gear has 3 properties : 
- Ratio : The actual gear ratio.
- Down Ratio : RPM Ratio when we have to shift to previous gear.
- Up Ratio : RPM Ratio when we have to shift to Next gear.  
`First gear with ratio of 0 is considered to be Neutral gear, any gear with array index lower than that is reverse and any gear with array index higher than that is forward gear.` 
---
## Suspension Trace Type Query
Channel for traces.  

## Damping Correction Multiplier 
The amount of force we apply to oppose the suspension force ( like an actual vehicle suspension damper) ranges from 0-1 and its relative to total suspension force .

## Scale Friction to Number  of wheels 
Will scale vehicle force by number of wheels . Should be on for vehicles that can change number of drive wheels to ensure an equal amount of force being applied to vehicle .

## Steer Curve 
how much to steer at a certain speed (KMH), should be 1 at 0 speed and should reduce as vehicles speeds up .
## Steer type : Under Development 

## Steer input Rise : 
How fast should input rise (number of frames it should take before steering goes from 0 to +-1 ).
## Steer input Fall : 
How fast should input rise (number of frames it should take before steering goes from +-1 to 0 ).

## Steering animation Speed
if you want fast input response but you want steering wheel turn slowly (only cosmetic ) to ensure realism this variable here is for you.

## Reverse as brake 
If we should use reverse as brake input ! ( turning this of not supported yet!) 

##  Wrong Direction Threshold  
If speed difference between Direction that vehicle is going and player input direction is higher than this then its time to reverse as brake.
## Stop Threshold 
Vehicle will auto brake if speed is lower than this speed to make sure that vehicle stays stationary at angled surfaces.
## Idle Brake input 
Brake input when there is no input .