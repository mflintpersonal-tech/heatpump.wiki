# Introduction

This Wiki describes the hardware and software requirements for implementing the system, and details a high-level view of the system design.
The complete system design is held with the Docs folder of the repository.

# Requirements
## Hardware
### Smart switches
The system turns on/off the DHW and CH zones using smart switches (Shelly devices, although anything can probably be used, providing it exposes a control API). These switches must replace any existing 'dumb' controllers which feed into the Grant EP001 unit (or similar). They only need to provide on/off functionality, and must have a amp rating of at least 5 (the entire Grant control system is protected by a 5 amp fuse, as detailed in the Grant installation guide - any higher inductive load is handled by a contactor, or similar, within the electronic scheme).

**Example**

I use a Shelly1 for DHW control, and a Shelly2PM for the two CH zones I have. These are rated at 10 amps, and expose a RESTful API, run locally on the devices i.e. the internet can be down and they'll still work. Additionally they can run scripts locally, to provide a crude backup controller if there's an issue with the computer running this suite. They also support BLE scanning which I use to 'boost' access to remote thermometers.

### Smart Thermometers
To provide temperature and humidity readings for the system to determine heating requirements. The Grant unit itself exposes the values of the external unit temperature, and the DHW tank temperature, but the indoor control unit is usually placed in a less then ideal location (i.e. it doesn't give a true idea of the indoor temperature), so having additional temperature readings in better locations is helpful. I have an additional outdoor thermometer as well to balance the impact of solar gain on the Grant unit's external temperature pribe.

**Example**

The suite will passive scan and read data from Switchbot and Govee smart thermometers. INCLUDE MODEL NUMBERS

### SBC
### Temperature Probes
### RS485/Modbus Interface

