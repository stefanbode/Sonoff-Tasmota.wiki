This driver supports up to 4 shutters on the ESP8266 with and without input switches (e.g. wall switches to manually override) and also with normal power ON/OFF motors and with momentary pulse motors. With 4 shutters you need at least 8 relays. I suggest to use something like the PCF8475 for this purpose to avoid GPIO mess.

The assumption is that the first Relay OPENS the shutter and the second relay CLOSES the shutter. Anyhow, you can define which relay is the first one, as long it is relay 1,3,5,7,... (only odd numbers will work)

Make sure you configure your device to have at least 2 outputs, say a Sonoff Dual R2, else the below won't work.

Enable shutter support with SETOPTION80 1. There are three different hardware shutters / hardware shutter wireing supported:
1. Normal Operation (relay1 OFF/DOWN, relay2 OFF/UP), INTERLOCK ON, No PULSETIME and set relay pairs that are in the INTERLOCK e.g. INTERLOCK 1,2 to have Relay1 and Relay2 locked. (shuttermode=0)
2. Pulsemotors (relay1 OFF/DOWN PULSE), relay2 OFF/UP PULSE) INTERLOCK ON, PULSETIME1 2, PULSETIME2 2 and set relay pairs that are in the INTERLOCK e.g. INTERLOCK 1,2 to have Relay1 and Relay2 locked. (shuttermode=2)
3. Short Circuit Safe (relay1 OFF/ON, relay2 UP/DOWN) no additional options, no PULSETIME (shuttermode=1)

**After setting the options for shutter mode, you have to reboot the device.** Otherwise, the slider won't show up, and SHUTTER*DURATION commands will report "Shutter unknown". Send "shutterrelay1 1" or whatever your relay is and check what shuttermode is displayed:

```
00:00:00 Shutter accuracy digits: 1
00:00:00 Shutter 0 (Relay:1): Init. Pos: 20000 [100 %], Open Vel.: 100 Close Vel.: 100 , Max Way: 20000, Opentime 10.0 [s], Closetime 10.0 [s], CoedffCalc
: c0: 0, c1 200, c2: 200, c3: 0, c4: 0, binmask 3, is inverted 1, shuttermode 0
```

Please see the images at the end of this page for the Normal and Pulsemotors and for the Short Circuit-Safe configuration. Even if you do not have two motors, you will have 3 wires to connect.

You will see a new slider in the WebGUI to control the first shutter. Normally the shutterposition 0 is fully closed and shutterposition 100 is fully open. If you like it vice versa you can invert the shutter with the command SHUTTERINVERT 1. This is for example required if you use it with KNX.

![ShutterWeb1](https://github.com/stefanbode/stefanbode.github.io/blob/master/images/shutter_1.png)

There is a new video show how to calibrate the shutter:
https://www.youtube.com/watch?v=Z-grrvnu2bU

## Preparation:
* Measure the time to fully open your blinds (default 10s, max 255s): command: SHUTTEROPENDURATION 45 (e.g. for 45 seconds)
* Measure the time to fully close the blinds (default 10s, max 255s): command: SHUTTERCLOSEDURATION 30 (e.g. for 30 seconds)
* Define which is the first relay of your setup (default 1): command: SHUTTERRELAY 3 (e.g. for working with relay 3 and 4)
* Ensure switch ON relay 1 will OPEN the blinds
* Ensure switch ON relay 2 will CLOSE the blinds
* if your shutter reacts on pulses instead of duration the relay stay ON please define PULSETIME=2 on both relays. The behavior will change to a momentary switch that needs pulses to start and stop. 
* if your 50% opening does not correlate with the real physical opening you can adjust this. Move manually to physical 50% and write down the result from SHUTTERPOSITION(e.g. 63). CLOSE completely and use command SHUTTER50PERCENT 63. Restart.

## Operating:
Following commands are supported:
SHUTTEROPEN, SHUTTERCLOSE, SHUTTERSTOP, SHUTTERPOSITION(0-100). 0 = CLOSE, 100 = OPEN (if Inverted: 100 = CLOSE, 0 = OPEN)

## Rule Support:
Shutters also work in rules. There are two more events triggered you can use: SHUTTER#Moving and SHUTTER#Moved. The first one is triggered every second if the shutter is moving. The second one is triggered ONCE after the shutter stopped. If you have more than one shutter you CANNOT directly get an idea which shutter is moving.
Additionally, you can use the shutter direction or shutterposition to trigger an event.
The rule will look like

`Rule1 ON SHUTTER-1#position DO Publish hm/status/sonoff/level {"%value%"} ENDON`

You can also open/close or set a specific position on the shutter in rules

This Rule drive the second shutter to the same position after the first shutter reaches it.

`Rule2 ON SHUTTER-1#position DO SHUTTERPOSITION2 %value%" ENDON`



## Calibrating
Comands available: SHUTTEROPENDURATION, SHUTTERCLOSEDURATION, SHUTTERRELAY, SHUTTER50PERCENT, SHUTTERSETCLOSE, SHUTTERINVERT, SHUTTERCALIBRATION.

Set the SHUTTEROPENDURATION to the time the shutter needs to open completely. You can also use a fraction of seconds if you enter the number with a decimal point, e.g. 45.7 . Set the SHUTTERCLOSEDURATION at least to the time the shutter needs to close completely. If your shutter does not close completely or run too long on close you can define the CALIBRATION point of a closed shutter with SHUTTERSETCLOSE. Move the shutter to the close point and execute SHUTTERSETCLOSE command: the SHUTTERPOSITION will be reset to 0 (SHUTTERCLOSE).

## Support for momentary switch motors:
There are shutters that have two relays but only need a pulse to start or stop. Depending on the current situation a pulse will stop the shutter or send it into a specific direction. To use these kinds of shutters you have to define two PULSETIMERS on both relays. PULSETIME 1 definitely does not work and PULSETIME 2 seem to work. If your shutter moves too fast an does not react on a stop command, then increase PULSETIME to 3 or 4. 

## Support non-linear movements:
Some shutters need some time from totally closed until they begin in moving with the bottom-most part and opening the window. This often results that 50% open is only 30% or less. You can correct this by the calibration command SHUTTER50PERCENT to the value of 50% real opening. e.g. 63. setting the value to 0 or 50 resets the calibration. From 5% opening to 100% opening now the value should correlate to the physical opening. SHUTTERPOSITION 1-5 is doing the "rest".
Process:
* SHUTTERCLOSE (check, if completely closed)
* SHUTTER50PERCENT 50 (reset to default)
* move automatic or manually to real 50% opening. SHUTTERPOSITION and write down actual value e.g. 63
* SHUTTERCLOSE
* SHUTTER50PERCENT 63
* RESTART 1

## More support for non-linear movements:
If you really rely on the %-opening beeing the same like you do in the interface with SHUTTERPOSITION there is a granular calibration matrix available. Ensure before that SHUTTERCLOSE and SHUTTEROPEN hit more or less exactly the end positions. Ensure all calibration is to default:
* SHUTTER50PERCENT 50
* SHUTTERCALIBRATION 30 50 70 90 100
* RESTART 1
* SHUTTERCLOSE
Now move the shutter to the following positions (30 50 70 90 100) and measure in cm the opening. Please see the following example. 
* SHUTTERPOSITION 30
* SHUTTERPOSITION 50
* SHUTTERPOSITION 70
* SHUTTERPOSITION 90
* SHUTTERPOSITION 100

now put in your measurements as calibration:
SHUTTERCALIBRATION 15 50 100 150 180


## Tested stress situation
* you can change the SHUTTERPOSITION at any time. The shutter will stop and revert or update to the new position like you would expect. Also, open and close can be sent at any time
* actual position will be saved AFTER movement is ready and save for reboot. Restart during movement will lose the current position
* switching off/on the relay directly works. In momentary mode, the switches stop or start the motor. The firmware takes care of the direction and proper update of the position
* You can define SWITCH1 and SWITCH2 or BUTTON1 and BUTTON2 to manually control the shutter. Please be aware that it might require to set SWITCHMODE1 4 and SWITCHMODE2 4 (inverse follow) to get a proper behavior.

## Special configuration for SONOFF DUAL required
In sonoff_template.h, in section Sonoff Dual R2, replace the line

`GPIO_KEY1, // GPIO10 Button on casing with `

`0, // GPIO10 Button on the casing`

then in configure module section you're able to select button 1 for GPIO0 (before was not available), and button 2 for GPIO9.

## Home Assistant support
It looks like the following configuration makes the shutter completely work in homeassistant. Please take this as an example. You need to change topics and templates to your configuration. Note that this example are outdated from HA 0.82 version:
```
cover:
 - platform: template
   covers:
     tapparella_studio:
       friendly_name: "Tapparella Studio"
       position_template: "{{ states.sensor.posizione_tapparella_studio.state | int }}"
       open_cover:
         service: mqtt.publish
         data:
           topic: 'cmnd/tapparellaStudio/shutteropen'
       close_cover:
         service: mqtt.publish
         data:
           topic: 'cmnd/tapparellaStudio/shutterclose'
       stop_cover:
         service: mqtt.publish
         data:
           topic: 'cmnd/tapparellaStudio/shutterstop'
       set_cover_position:
         service: mqtt.publish
         data_template:
           topic: 'cmnd/tapparellaStudio/shutterposition'
           payload: '{{position}}'
```

Here another example of onother user integrated into home-assistant in a different way:

```
platform: mqtt
name: "Test"
availability_topic: "hm/tele/sonoff_cover/LWT"
state_topic: "hm/stat/sonoff_cover/RESULT"
command_topic: "hm/cmnd/sonoff_cover/backlog"
value_template: '{{value_json.shutterposition1}}'
qos: 1
retain: true
payload_open: "SHUTTEROPEN"
payload_close: "SHUTTERCLOSE"
payload_stop: "SHUTTERSTOP"
state_open: "ON"
state_closed: "OFF"
payload_available: "Online"
payload_not_available: "Offline"
optimistic: true
tilt_command_topic: 'hm/cmnd/sonoff_cover/shutterposition'
tilt_status_topic: 'hm/cmnd/sonoff_cover/shutterposition'
set_position_topic: 'hm/cmnd/sonoff_cover/shutterposition'
tilt_min: 0
tilt_max: 100
tilt_closed_value: 0
tilt_opened_value: 100
```
Starting from Home-assistant ver. 0.82.0 configuration requirements has been changed. Below you can find example of new configuration for roller shutter with position option. It supposes you have configured the value `%prefix%/%topic%/` in the Full Topic MQTT parameter.  Please, replace "sonoff" with your configured (full) topic:

```
cover:
  - platform: mqtt
    name: "Balcony Blinds"
    availability_topic: "tele/sonoff/LWT"
    payload_available: "Online"
    payload_not_available: "Offline"
    position_topic: stat/sonoff/SHUTTER1
    position_open: 100
    position_closed: 0
    set_position_topic: "cmnd/sonoff/shutterposition"
    command_topic: "cmnd/sonoff/backlog"
    payload_open: "SHUTTEROPEN"
    payload_close: "SHUTTERCLOSE"
    payload_stop: "SHUTTERSTOP"
    retain: false
    optimistic: false
    qos: 1
```
You can check [Issues post 130](https://github.com/stefanbode/Sonoff-Tasmota/issues/130) about this configuration.

To make Home-Assistant keep persistence of shutter position through reboots, execute following command in Tasmota console:

```
PowerRetain 1
```


## Adding more than ONE shutter
All commands support an INDEX after the command like SHUTTERPOSITION3 45 to open shutter 3 to 45%. By default, ONLY shutter 1 is enabled. To enable the second shutter you must send the command SHUTTERRELAY2 3 or whatever your relays is for that shutter. As long as it is not 0, it will now show up and let you define all the other values, too. Shutters must be enabled ONE after another (1,2,3,4). You cannot disable the shutter in the middle. e.g. SHUTTERRELAY2 0. In this case the software prevents the mess and go back to just ONE shutter, even if SHUTTERRELAY3 and 4 is defined.

![ShutterWeb4](https://github.com/stefanbode/stefanbode.github.io/blob/master/images/shutter_4.png)

Normal wire configuration with a PCF as digital IO (example):
![Normal wire](https://github.com/stefanbode/stefanbode.github.io/blob/master/images/Normal%20Wire_Steckplatine.png)

Short Circuit safe wire configuration  with a PCF as digital IO (example):
![ShortCicuitSafe](https://github.com/stefanbode/stefanbode.github.io/blob/master/images/Short_Cicuit%20Safe_Steckplatine.png)

Here a typical logfile (loglevel4) how it should look like when starting from shutteropen. First command ist "shutterclose" after closeing open it to 50% with "shutterposition 50"

```
00:00:00 Shutter accuracy digits: 1
00:00:00 Shutter 0 (Relay:1): Init. Pos: 20000 [100 %], Open Vel.: 100 Close Vel.: 100 , Max Way: 20000, Opentime 10.0 [s], Closetime 10.0 [s], CoedffCalc
: c0: 0, c1 200, c2: 200, c3: 0, c4: 0, binmask 3, is inverted 1, shuttermode 0
....
....
16:40:08 SRC: Serial
16:40:08 CMD: Group 0, Index 1, Command "SHUTTERCLOSE", Data ""
16:40:08 shutterposition in: payload 0, index 1, source 7
16:40:08 lastsource 7:, realpos 20000, target 0, payload 0
16:40:08 Start shutter in direction -1
16:40:08 SRC: Shutter
16:40:08 Switched relay: 2 by Shutter
16:40:08 MQT: hm/status/sonoff/RESULT = {"POWER2":"ON"}
16:40:08 MQT: hm/status/sonoff/POWER2 = ON (retained)
16:40:08 MQT: hm/status/sonoff/RESULT = {"shutterclose1":100}
16:40:09 Shutter 0: Real Pos: 18500, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 0.8  [s]
16:40:09 CFG: Saved to flash at 3F6, Count 1438, Bytes 3824
16:40:10 Shutter 0: Real Pos: 16600, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 1.7  [s]
16:40:11 Shutter 0: Real Pos: 14600, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 2.7  [s]
16:40:12 Shutter 0: Real Pos: 12600, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 3.8  [s]
16:40:13 Shutter 0: Real Pos: 10600, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 4.7  [s]
16:40:14 Shutter 0: Real Pos: 8600, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 5.7  [s]
16:40:15 Shutter 0: Real Pos: 6600, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 6.7  [s]
16:40:16 Shutter 0: Real Pos: 4600, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 7.7  [s]
16:40:17 Shutter 0: Real Pos: 2600, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 8.7  [s]
16:40:18 Shutter 0: Real Pos: 600, Target 0, source: Shutter, start-pos: 100 %, direction: -1, rtcshutter: 9.7  [s]
16:40:18 Shutter 0: Real Pos. 0, Stoppos: 0, relay: 1, direction -1, pulsetimer: 0, rtcshutter: 10.1 [s], operationtime 0
16:40:18 MQT: hm/status/sonoff/SHUTTER1 = 100 (retained)
16:40:18 SRC: Shutter
16:40:18 Switched relay: 2 by Shutter
16:40:18 MQT: hm/status/sonoff/RESULT = {"POWER2":"OFF"}
16:40:18 MQT: hm/status/sonoff/POWER2 = OFF (retained)
16:40:18 MQT: hm/status/sonoff/RESULT = {"SHUTTER-1":{"position":100, "direction":0}}
16:40:19 CFG: Saved to flash at 3F5, Count 1439, Bytes 3824
16:40:23 WIF: Checking connection...
16:40:23 WIF: Connected
16:40:27 CMD: shutterposition 50
16:40:27 SRC: Serial
16:40:27 CMD: Group 0, Index 1, Command "SHUTTERPOSITION", Data "50"
16:40:27 shutterposition in: payload 50, index 1, source 23
16:40:27 lastsource 23:, realpos 0, target 10000, payload 50
16:40:27 Start shutter in direction 1
16:40:27 SRC: Shutter
16:40:27 Switched relay: 1 by Shutter
16:40:27 MQT: hm/status/sonoff/RESULT = {"POWER1":"ON"}
16:40:27 MQT: hm/status/sonoff/POWER1 = ON (retained)
16:40:27 MQT: hm/status/sonoff/RESULT = {"shutterposition1":50}
16:40:27 Shutter 0: Real Pos: 200, Target 10000, source: Shutter, start-pos: 0 %, direction: 1, rtcshutter: 0.1  [s]
16:40:27 CFG: Saved to flash at 3F4, Count 1440, Bytes 3824
16:40:28 Shutter 0: Real Pos: 2200, Target 10000, source: Shutter, start-pos: 0 %, direction: 1, rtcshutter: 1.1  [s]
16:40:29 Shutter 0: Real Pos: 4200, Target 10000, source: Shutter, start-pos: 0 %, direction: 1, rtcshutter: 2.1  [s]
16:40:30 Shutter 0: Real Pos: 6200, Target 10000, source: Shutter, start-pos: 0 %, direction: 1, rtcshutter: 3.1  [s]
16:40:31 Shutter 0: Real Pos: 8200, Target 10000, source: Shutter, start-pos: 0 %, direction: 1, rtcshutter: 4.1  [s]
16:40:32 Shutter 0: Real Pos. 10000, Stoppos: 50, relay: 0, direction 1, pulsetimer: 0, rtcshutter: 5.0 [s], operationtime 2
16:40:32 MQT: hm/status/sonoff/SHUTTER1 = 50 (retained)

16:40:32 SRC: Shutter
16:40:32 Switched relay: 1 by Shutter
16:40:32 MQT: hm/status/sonoff/RESULT = {"POWER1":"OFF"}
16:40:32 MQT: hm/status/sonoff/POWER1 = OFF (retained)
16:40:32 MQT: hm/status/sonoff/RESULT = {"SHUTTER-1":{"position":50, "direction":0}}
```
