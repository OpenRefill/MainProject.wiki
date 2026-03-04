# Architecture Overview
The nomenclature, aka part names, are defined in the overview document. Included in this document are flow diagrams describing how parts relate to each other. Please see this [document](https://docs.google.com/document/d/16rocU9CtjXInEVT0M9_qUEMrPQvlD4tqbAe-cd7Td-g/edit?usp=sharing) first.

# Contribution Requests (Roadmap and Known Issues)

## Key Decisions and Specifications
These specifications will guide the following. They include:
- number of dispensers per cabinet
- user interface (screen, buttons, trigger)
- accuracy target percentage
- min and max dispense volumes
- total component cost target
- hopper volume
- hopper type/container/bottle
- target cabinet size

## Documentation 
- convert CAD models to open-source CAD

## Mechanics and Electro-Mechanics
- load-cell: the current loadcell orientation is wrong, and needs to be corrected. 
- single chassis, ease of access: the current chassis design need to be redone to:
  - improve access
  - refill hopper from front/top
  - ensure tube (pipe) vacuum/suction side is short and straight
- Motors/Pump:
 - consider/compare other pumps. Must be able to pump viscous fluids
- flow sensor: consider/research flow sensor options
- replace current trigger design with more robust mechanical design

## Electronics (PCB)
- integrate 3 ESP microcontrollers into a single microcontroller
- replace resistor "bridge" design for buttons and trigger with e.g. IO expander
- integrate ICs onto main PCB (excluding loadcell modules)
- use e.g. I2C expander to connect to loadcell ADC / amplifier
- custom or alternative loadcell amplifier to read all loadcells
- use locking type sockets (e.g. JST PH), which can only be plugged in one-way round
- add RTC
- (UI) use 3 (min, med, large) buttons instead of 4
- flow sensor(s) integration
- (power) fix power supply: 
 - better power input socket/plug  
 - remove need for buck/boost
 - select better power supply


## Firmware
- drop dependency on Azure IOT-hub, replace with MQTT comms to own light-weight solution
- integrate 3 ESP firmware programs into the single controller
- set language
- establish comms interface protocol to cloud
  

## Cloud and Reporting
- custom light-weight dispenser interface,

## Auxiliary Components 
- replace Bluetooth printer with e.g. a serial printer
