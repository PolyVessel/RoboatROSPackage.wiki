# Node Layout

Node layout is diagramed on [here](https://viewer.diagrams.net/?highlight=154734&title=PolyVessel#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1yGDS2Z6j6ftBw9zyAwTEtmnd2fPvAOCK%26export%3Ddownload)

# Message Descriptions

### Topic: `/user/command`
* Message Type: `std_msgs/String`
* Possible Values:
  * "STOP"
  * "MANUAL"
  * "AUTO"

### Topic: `/e_stop`
* Message Type: `std_msgs/Bool`
* Possible Values:
  * True (E-Stop Engaged)
  * False (Normal Operation)

### Topic: `/user/throttle`
* Message Type: `roboat_pkg/msg/ThrustVector2`
* Possible Values:
  * <LeftThrustFloat32, RightThrustFloat32>

### Topic: `/thrust/throttle`
* Message Type: `roboat_pkg/msg/ThrustVector`

### Topic: `/sensor/gps_info`
* Message Type: `roboat_pkg/msg/GPSInfo`
