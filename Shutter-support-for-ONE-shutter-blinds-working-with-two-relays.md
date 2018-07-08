This is the first implementation to support ONE shutter per ESP8266 device. You cannot control more than ONE shutter.

The assumption is that the first Relay OPENS the shutter and the second relay CLOSES the shutter. Anyhow you can define which relay is the first one, as long it is relay 1,3,5,7,... (only odd numbers will work)

To enable the functionality Setoption14 and setoption81 must be set (=on) to enable the INTERLOCK of relays. These prevent a shortcicrcuit.

The functionality itself is enabled with setoption80 = ON. Now you will see a new slider in the WebGUI to control the slider.

## Preparation:
* Measure the time to fully open your blinds (default 10s): command: shutteropenduration 45 (e.g. for 45 seconds)
* Measure the time to fully close the blinds (default 10s): command: shuttercloseduration 30 (e.g. for 30 seconds)
* Define which is the first relay of your setup (default 1): command: shutterrelay 3 (e.g. for working with relay 3 and 4)
* Ensure switch ON relay 1 will OPEN the blinds
* Ensure switch ON relay 2 will CLOSE the blinds
* if your shutter react on pulses instead of duration the relay stay ON please define PULSETIME on both relays. The behavior will change to a momentary switch that need pulses to start and stop. Changing the position during the shutter operates may not work completely.

## Operating:
Following commands are supported:
shutteropen, shutterclose, shutterposition (0-100)

## Tested stresssituation
* you can change the shutterposition at any time. The shutter will stop and revert or update to the new position, like you would expect. Also open and close can be send at any time
* actual position will be saved AFTER movement is ready and save for reboot. Restart during movement will loose the current position
* switching off the relay directly works, but position will not reflected in slider or anywhere else. The system is then you of sync.