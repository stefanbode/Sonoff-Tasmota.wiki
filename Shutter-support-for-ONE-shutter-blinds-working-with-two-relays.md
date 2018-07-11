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
* if your shutter reacts on pulses instead of duration the relay stay ON please define PULSETIME on both relays. The behavior will change to a momentary switch that needs pulses to start and stop. Changing the position during the shutter operates may not work completely.

## Operating:
Following commands are supported:
shutteropen, shutterclose, ,shutterstop, shutterposition (0-100). 0 = CLOSE, 100 = OPEN

## Support for momentary switch motors:
There are shutters that have two relays but only need a pulse to start or stop. Depending on the current situation a pulse will stop the shutter or send it into a specific direction. To use these kinds of shutters you have to define two PULETIMERS on both relays. PULSETIME=1 definitely does not work and PULSETIME=5 does work reliably. Please find out which value is best for your configuration.

## Tested stresssituation
* you can change the shutterposition at any time. The shutter will stop and revert or update to the new position like you would expect. Also, open and close can be sent at any time
* actual position will be saved AFTER movement is ready and save for reboot. Restart during movement will lose the current position
* switching off/on the relay directly works. In momentary mode, the switches stop or start the motor. The firmware takes care of the direction and proper update of the position
* You can define SWITCH1 and SWITCH2 to manually control the shutter

## Home Assitant support
It looks like the following configuration makes the shutter completely work in homeassistant. Please take this as an example. You need to change topics and templates to your configuration.

`cover:`
 `- platform: template`
   `covers:`
     `tapparella_studio:`
       `friendly_name: "Tapparella Studio"`
       `position_template: "{{ states.sensor.posizione_tapparella_studio.state | int }}"`
       `open_cover:`
         `service: mqtt.publish`
         `data:`
           `topic: 'cmnd/tapparellaStudio/shutteropen'`
       `close_cover:`
         `service: mqtt.publish`
         `data:`
           `topic: 'cmnd/tapparellaStudio/shutterclose'`
       `stop_cover:`
         `service: mqtt.publish`
         `data:`
           `topic: 'cmnd/tapparellaStudio/shutterstop'`
       `set_cover_position:`
         `service: mqtt.publish`
         `data_template::`
           `topic: 'cmnd/tapparellaStudio/shutterposition'`
           `payload: '{{position}}'`