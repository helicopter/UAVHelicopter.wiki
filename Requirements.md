
# Helicopter Requirements:
- The flight controler shall be able to toggle from auto flight, to manual flight while on the ground or in the air
- the FC shall be able to toggle from auto flight to manual flight and back and forth
  rationale: This is because accidentally switching back to autopilot could be bad if this isn't taken into consideration. e.g. if the altimeter is 'stopped' and we accidentally go back into auto mode, the altitude could be off.
- the FC shall initially utilize the digital flybar less system.
 rationale: this is because in order to flip back to manual mode, the flybarless system will be needed
- at a later point in time, the system shall be tested without the flybarless system
- the helicopter shall be able to hover 10 feet above the ground in auto mode. 
- the helicopter shall be able to take off in autopilot mode, and land in autopilot mode. 

# Ground Control Station Requirements:
- the ground control station shall receive telemetry data from the helicopter
- the telemetry values shall be graphed over time
- the user shall be able to select which graphs to display
- each graph shall be able to be moved around like sub windows in a larger window
- the GCS shall display the most recent values of the telemetry data in a side panel 
- the GCS shall be able to send gain values to the helicopter
- the GCS shall be able to forward control values from the helicopter to the simulator
- the GCS shall be able to forward state values from the simulator to the helicopter
- the GCS shall be able to send GPS coordinates, altitude information, and compass way point information
  rationale: this is to test that the helicopter can properly interpret way points, and turn properly based on compass values. 
- the GCS shall have the ability to save the incoming telemetry data to a csv file
- the gcs shall have the ability to save the incoming 'input' data (so save both input values like position information from the simulator, gps data, yaw data, etc, and output data from the FC system like servo control values)
- (out of scope) the GCS shall have the ability to 'play back' input and/or output data.

# Cell phone requirements
- the cell phone shall be able to set gps coordinates for travel via google maps
- the cell phone shall have two 'joystick' like controls which will control the altitude, and travel directions
