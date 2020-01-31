# Overview

# To Do
- [ ] Create Connector Wiring Diagram
- [ ] Add Resistor to Wiring Diagram

# Table of Contents
1. __[Original Tractor System](#opc-system-v0)__
2. __[Tractor Safety System (2014)](#system-v1)__
3. __[Tractor Safety System (2020)](#system-v2)__


## OPC System
The original B7510 platform on which Kubo is built has built-in systems to ensure that the driver never activates or operates the vehicle in an unsafe state. This system consists of a set of safety switches that sense the state of the vehicle, relays that control the electrical transfer from the battery to various components that start or run the tractor, and an integrated circuit known as the Operator Presence Controller (OPC). For more information, please consult the B7510 Workshop Manual (NOT the Operator's Manual).

_The following image shows the schematic for the OPC circuit from the aforementioned manual:_

[[images/200126_gravl_opc-wiring-diagram.jpg]]

Kubo is a B7510DTN, which stands for Dual Tractor 4wd, Narrow Specialty Tractor ([source](https://www.tractorbynet.com/forums/owning-operating/262010-tractor-acronyms-2.html)). As such, in the diagram above, there is no Mid PTO Switch (10) due to the lack of bucket attachment capability.

**Switches**  
+ Rear PTO Switch: The Power Take-Off switch on the left hand side of the seat is connected - ensures that the Power Take-Off does not start spinning when the tractor starts.
+ Seat Switch 1: Seat Switch 1 underneath the seat is connected - ensures that the operator is sitting the seat when the tractor starts.  
  + *Note: this switch has been bypassed with a jumper so that the tractor will start without an operator in the seat.*
+ Seat Switch 2: Seat Switch 2 underneath the front lip of the seat is disconnected - ensures that the seat is not tipped forward when the tractor starts.
+ HST Pedal Switch: Hydrostatic Transmission Pedal Switch near the velocity pedal is connected - ensures that the pedal is in the neutral position when the tractor starts.
+ !!! Clutch Pedal Switch: Clutch Pedal Switch underneath left side of the tractor is connected - ensures that the clutch pedal is pressed when starting the tractor.  
  + *Note: this switch is on the output of the OPC rather than the input, which means that the OPC can output a "start" signal, but if the clutch is not depressed, the Engine Stop Solenoid will allow the engine to start, but the Starter will not receive power to start the tractor.*

**Controls**
+ Key Stop Relay (KSR): KSR connects battery power to the Engine Stop Solenoid when it is activated by the OPC.
+ Starter: Starter turns over the engine the first few times to get the enginer started when it is provided power by the OPC.
  + *Note: the Clutch Pedal Switch must be depressed*


_The following image shows the location of the OPC and Key Stop Relay (KSR):_

[[images/200126_gravl_opc-dashboard-diagram.jpg]]

# System V2

## Emergency Stop System Intent
Kubo has multiple Emergency Stop (EStop) buttons placed in accessible locations throughout the vehicle. all of these buttons are latching switches that break a circuit when pressed, and are all connected in series. This circuit is intended to perform two functions when an EStop is pressed:
1. Stop tractor engine
2. Cut motor power

An appropriate circuit design would perform these two functions while optimizing two additional constraints:
1. Draw a minimal amount of additional current
2. Maintain a factor of safety such that the tractor starts across a wide range of battery voltages

Experiments and calculations were performed to design this circuit: [[Safety System Electrical Experiments]]. The results from this work demonstrated three conclusions:
1. The relays must be installed in parallel to ensure that sufficient current is supplied for switching.
2. When the relays are installed in parallel, a sufficient margin of resistance exists to account for the resistance of the estop wiring circuit.
3. The minimal resistance of the estop wiring circuit requires an additional 10 Ohm resistor to be installed to follow Constraint 1.

_The following image shows additional proposed wiring in black, and current wiring in grey. The new hardware shown below is listed on the wiki page [[Kubo: Hardware]]:_

[[images/200127_gravl_safety-wiring-diagram.png]]

## Hardware
| Image | Hardware | Links | Count |
|-------|----------|-------|-------|
| <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSWVuzpAuZ_3jSiI-Jqop-8l9sGVEARh-nKKFlPHJ_BSMCVKLiD" width=150> <br/>  | BACO Mushroom Head Stay-put Estop | ([reference](http://www.baco-international.com/sites/all/images/files/E_Stops.pdf)) | 4x |
| <img src="https://www.parts-express.com/Data/Default/Images/Catalog/Original/330-073_HR_0.jpg" width="150"> | 12 VDC 30-40A Automotive Relay | ([reference](https://www.parts-express.com/12-vdc-automotive-5-pin-relay-spdt-30-40a-bosch-type--330-073)) | 2x |
| <img src="https://www.parts-express.com/Data/Default/Images/Catalog/Original/330-080_HR_0.jpg" width="150"> | Philmore Relay Socket | ([reference](https://www.youdoitelectronics.com/philmore-relay-socket-as-1217?fee=2&fep=10620)) | 2x |
| <img src="http://www.bestboatwire.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/h/h/hhf-atc-fuse-holder.jpg" width="150"> | Bussmann Inline Fuse Holder | ([reference](https://www.youdoitelectronics.com/bussmann-in-line-fuse-holders-for-atc-blade-fuses-bp-hhg-rp)) | 1x |
