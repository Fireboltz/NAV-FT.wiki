<h1 align='center'>NAV-FT</h1>

## Screens:

- These are the different screens present in the application:
    - Login screen
    - Vehicle data search screen
    - Testing screen
    - Automated Test screen
    - Final report screen


## Vehicle Data Search

RTO enters the license plate number and gets the details of the previous test and the schedule of the next test.

## Form Filling Fields:

Fields to be filled by the RTO during the testing Phase
| SNO  |item   | CMVR  | Check  |  Type of test | Method of test  |
|---|---|---|---|---|---|
| 1  | Typers  |Cut,deformation, thread case wear   | Visual, wheel tester  |   | Pic needed  |
| 2  | Steering  |  98 | Gear backlash, kingpin, stub, axle, steering freeplay  |manual(check free)   |  |
| 3  | Engine  | 120  | Noise level 85 dB, vibration, leakage, missing, Performance.  |Engine analyser/engine dynamo meter   |   |
| 4  | Suspension  |   | Leaf Spring, position, clamping, shock absober, center bolt, bushes, shackles  |    |  |
| 5  | Horn   |   |  Electrical,bulb horn,pressure horn |  Noise meter for decibel |   |
|  6 |  Brake |96, 97   | Stopping distance at 30 kmph<13 meters, parking brake, brake oil leakage    | Brake tester  |   |
| 7  | Lamp/Signal  |   | Headlamp, parking, turn signals, top lights, reflectors,stop lights
  | Visual / Lumino scope | Pic needed  |
| 8  | Embossing of chassis E/G  | 122  | Chassis No.,engine no.,iden to plate,manufacturing month and year | Visual  |  Pic needed |
| 9  | Speedometer |117, 118    |  Speedometer functioning (speed governor in the stage carriage)  |  Visual |   |
|  10 | Painting  | 1  | As per act and rule, N.P., N.P.local, stage carriage,school,AITP, |   | Pic needed  |
| 11  | Wiper  | 119  |  Wiper fitment/functioning |Visual   | 
Video needed|
| 12  |  Body |  93 | Seating, mudguard,   | emergency gate, window size,  | Visual  |
|  13 |  Electricals | 101 to 110  | Insulation, switches, starter,  | accessories, doom light, spark arrester |   |
|  14 | Finishing  | Riveting, welding bonnet, crank  | case cover etc.  |   |   |
|  15 | Road test  | 99  | Clutch, transmission,   | differential axles and   | performance  |
| 16  | others  |   | As per notification and permit condition  |   |   |
|  17 |  Pollution |  115 | Pollution level of vehicle  | Smoke meter, gas analyzer  |   |
|  18 | Safety Glasses  | 100  | Wind screen and windows  | Visual/certificate of manufacture  | Pic needed  |
| 19  | Safety Belts  | 125  | Fitment/functions  | Visual  |Pic needed   |
| 20  | Class labels/emergency information panel   | 134, 130  | Manner of display /size  | Visual  |   |

## Additional Fields

- The picture of the license plate of the vehicle when the test is happening
- Time stamping and Geo location tagging for all the images. 

## Automated Testing Part
| SNO  |item   | CMVR  | Check  |  Type of test | Method of test  |
|---|---|---|---|---|---|
| 1  |  Tyre | 94,95  | Cut,deformation,thread case wear   | Visual, wheel tester  |  CNN |
| 2  | Horn  |   | Electrical,bulb horn,pressure horn  | Noise meter for decibel  | Mic of the smartphone can be used |
| 3  | Brake  | 96, 97  | Stopping distance at 30 kmph<13 meters, parking brake, brake oil leakage  | Brake tester  |  YOLO |
| 4  | Lamp/Signal  |     | Headlamp, parking, turn signals, toplights, reflectors,stop lights| Visual / Lumino scope| illuminance measurement with phone |
|  5 |  Embossing of chassis E/G |  122 | Chassis No.,engine no.,iden to plate,manufacturing month and year  | Visual  |  Visual |
| 6  | Speedometer  | 117, 118  | Speedometer functioning (speed governor in the stage carriage)  | Visual  |   |
| 8  | Wiper  | 119  |Wiper fitment/functioning   | Visual  | Object Tracking  |
|  9 |  
Safety Glasses | 100  | Windscreen and windows  |  Visual/certificate of manufacture |   |

## Final Report Screen

Based on the data entered, every field has its weightage and then the system decides if the vehicle is fit or not also gives a final fitness score.
  

