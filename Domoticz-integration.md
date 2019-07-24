# Prepare Docmoticz
( I suppose you already have a MQTT server installed, like [mosquitto](https://mosquitto.org/)  )
1. You need to create a dummy Shutter module 

![](https://github.com/roondar/shutter-domoticz/blob/images/blind.JPG?raw=true)

![](https://github.com/roondar/shutter-domoticz/blob/images/blind2.JPG?raw=true)

2. After we flash Tasmota, you need to configure the Sonoff DualR2 like this

* **Nothing to add on Domoticz parameters.**

![](https://github.com/roondar/shutter-domoticz/blob/images/domoticz.JPG?raw=true)

* Module config:

![](https://github.com/roondar/shutter-domoticz/blob/images/module.JPG?raw=true)

* MQTT parameters:
![](https://github.com/roondar/shutter-domoticz/blob/images/mqtt.JPG?raw=true)


# Install with docker
1. You need to have Docker on your server.
Follow the official guide and pick up your distribution https://docs.docker.com/install/linux/docker-ce/
After that you'll have docker command avaible.

2. Next you'll need have docker-compose command 
Follow this ghuide https://docs.docker.com/compose/install/

3. Install git command, it's depend of your distribution
 git clone https://github.com/roondar/shutter-domoticz.git
 cd shutter-domoticz


# Install without docker
To be completed