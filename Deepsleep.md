DeepSleep support up to 136 Years (deepsleep=xxx [sec]). Support also 1day or more deepsleep. Just define deepsleep e.g. 1 day = 86400. (wakes up every hour for <0.3 seconds until time reached. just set deepsleep through serial or MQTT to a value in sec from 10 - 4.294.967.295 (136 Years :-))

The general ESP8266 has a limitation of ~71minutes maximum deepsleep. To overcome the limitation there is a small wakeup required, decrease remaining time and go to sleep again. The remaining time is stored in RTC memory. As long as the battery is connected this should work fine. It makes no sense to store in Flash, because of frequency and the start time to ready the flash takes much longer than RTC roundtrip.

It also makes it easier to "reset". Just disconnect for a second from power and RTC is wiped on next reboot.Alternative you can define a deepsleep switch for temporary disable deepsleep. See below.

Please be aware that minimum deepsleep time is 15 Seconds and that for a wakeup as always you have to connect the RST pin with the D0/GPIO16 pin because the wake-up signal is sent through D0/GPIO16 to RST

If you want **temporary to disable the deepsleep** mode you can use any PIN and connect this through a 10k resistor to ground. Also using the GPIO16 like in ESPeasy is valid. You can define the PIN in the configuration window as shown below.

![](https://user-images.githubusercontent.com/16225290/38554951-c2c8689e-3cc4-11e8-970a-421147141bdb.png)
 
If you want to execute some command or a special script BEFORE the device go into deepsleep you can use FUNC_SAVE_BEFORE_RESTART as a predefined hook to implement your own procedure. For sure there is a code change required. If you want to use rules you can use the event System#Save. This will be executed just before deepsleep

### General Timing of deepsleep algorithm
Let's assume you have set deepsleep to 3600 and teleperiod 300. First start of the device will be 8:00am.
The device will start and connect Wifi. Next a correct time must be get from one of the ntpserver and a successfull connect to MQTT must be established. Now the device has all prerequisites for going into deepsleep.
The Trigger of a deepsleep is the TELEPERIOD event. In this case the teleperiod will occur after 300seconds (5minutes). Data will be measured and send through MQTT. Now deepsleep can happen. It changes the LWT topic on MQTT to Offline and calculates the new sleeping time to wake-up at 9:00am (3600sec after the last wakeup). At 9:00am all things happen again.
If you want to minimize the uptime you can decrease TELEPERIOD down to 5 seconds. Time will count AFTER MQTT connected. Also in this case the device will wake up at 9:00am even if the uptime was much smaller. If the device missed a wake-up it will try a start at the next event. In this case 10:00am.

I found some side-effects on the WEMOS D1 that I want to share. I use one GPIO to trigger a BC337 transistor to switch OFF all of my connected devices during deepsleep. I found out that not all PIN behave the same during deepsleep. Some PINs go HIGH, some LOW, some FOLLOW the relay but work only on FET transistors. As soon as current flow they go LOW. Here is the list of found behavior (D0 excluded because of wake-up pin):

* D1: KEEP STATE, go LOW if resistance to ground < infinite
* D2: KEEP STATE, go LOW if resistance to ground < infinite
* D3: HIGH
* D4: HIGH
* D5: HIGH, go LOW if resistance to ground < infinite
* D6: HIGH, go LOW if resistance to ground < infinite
* D7: HIGH, go LOW if resistance to ground < infinite
* D8: LOW

## Explanation of loglevel 5 Output:


platformio.ini
xsns_35_tx20.ino
xdrv_97_shutter.ino
settings.h
i18n.h
Welcome
settings.ino
xdrv_10_rules.ino
sonoff.h
Incompatible Packages
sonoff.ino
xsns_28_tm1638.ino
xdrv_20_hue.ino
my_user_config.h
A hackable text editor for the 21st Century
For help, please visit

The Atom docs for Guides and the API reference.
The Atom forum at discuss.atom.io
The Atom org. This is where all GitHub-created Atom packages can be found.
Show Welcome Guide when opening Atom
atom.io ×
sonoff.ino
xsns_05_ds18x20.ino
xsns_06_dht.ino
xdrv_interface.ino
Settings
support_command.ino
sonoff.h
platformio.ini
sonoff_version.h
README.md
Incompatible Packages
xdrv_10_rules.ino
xdrv_02_mqtt.ino
sonoff_post.h
sonoff_template.h
PubSubClient.h
user_config_override.h
xsns_93_voltage.ino
xsns_94_MQ_SENSOR.ino
xsns_02_analog.ino
xsns_05_ds18b20.ino
my_user_config.h
en-GB.h
xdrv_13_display.ino
xdrv_90_pcf8574.ino
settings.h
xdrv_97_shutter.ino
xnrg_05_pzem_ac.ino
xdrv_22_sonoff_ifan.ino
16
17
18
19
  •
20
21
22
23
24
  •
25
26
  •
27
28
  •
29
12
  •
13
  •
14
15

Changelog:
1.10 2019-09-04
- Fixed issue with wakeup not working. Calculate clock correction factor to meet deepsleep time. Real deepsleep is up to 10% related on chip
temperature. Correction factor will continuously improved at every wakeup. NTP Timeserver is required.
1.09 2019-09-02
- Fixed shutter: Relay executed by MQTT or serial did not get recognized by shutter driver.
1.08 2019-09-01
- Added two new triggers to rules (System#PreTele and System#PostTele). Mainly to switch on/off devices before and after TelePeriod
- changed deepsleep time calculation. Wakeup will now 100% in sync with time. E.g. you startet at 8:00am and define 3600 seconds, the device
will always wakeup near the full hour. A slightly shift will not happen anymore
1.07 2019-08-30
- Added two new triggers to rules to better control the shutters (SHUTTER#MOVING and SHUTTER#MOVED). Last one reports actual position of the
shutter.

**Note that deep sleep on ESP-01 is not possible without hardware modifications because it's required to connect GPIO16 to RST, see https://
github.com/stefanbode/Sonoff-Tasmota/issues/40. The same applies most likely to other modules like ESP-02, ESP-04 etc**

- Added Support for Shutter use-Case. In this case two relays are paired into one switch. Based on the value on the first relay the second
relay will set automatically. Use Setoption81 to set it. See Wiki.
- Added more support for the shutter Use-Case. The Setoption80 is required, if someone changes the target position if the shutter is still
operating. Please see Shutter wiki for more details.
- Added full support on RULES with shutter. Full control and new events Shutter#MOVING and Shutter#MOVED
- Added Alexa support for shutters through HUE Dimmer functionality. Not perfect but ok.


`13:08:43 MQT: hm/status/sonoff/INFO3 = {"RestartReason":"Deep-Sleep Wake"}`

This message reset TELEPERIOD=0. In this case TELEPERIOD=5.

`13:08:44 APP: Boot Count 84`

`13:08:44 CFG: Saved to flash at F4, Count 96, Bytes 3824`

TELEPERIOD==5 is reached, MQTT=UP and DATETIME is ok. Go for reporting

`13:08:48 MQT: tele/sonoff/STATE = {"Time":"2019-09-04T13:08:48","Epoch":1567595328,"Uptime":"0T00:00:14","UptimeSec":14,"Heap":24,"SleepMode":"Dynamic`
`","Sleep":50,"LoadAvg":20,"MqttCount":1,"Wifi":{"AP":1,"SSId":"MyWLAN","BSSId":"AA:FF:AA:AA:AA:AA","Channel":11,"RSSI":100,"LinkCount":1,"Downtime"`
`:"0T00:00:08","DeepSleep":300,"Heap":25160}}`

`13:08:48 MQT: tele/sonoff/SENSOR = {"Time":"2019-09-04T13:08:48","Epoch":1567595328,"ANALOG":{"A0":8}}`


All send. Now start shutdown procedure. First send MQTT offline

`13:08:48 MQT: state/sonoff/LWT = Offline`

Deepsleep is 300 sec. Therefore +-30 sec are allowed as deviation between proposed time between wakeup and real time between wakeup. Reporting in 0.1sec. In this case wakeup as 1 sec late.

`13:08:48 Timeslip 0.1 sec:? -300 < -10 < 300`

If the error is in range this is tagged as a normal wakeup where a drift can we recalulated

`13:08:48 Normal deepsleep? 1`

Recalculate a new drift that is a multiplyer for the next wakeup in 1/10000. In this case the multiplyer is 1.0257

`13:08:48 % RTC new drift 10257`

Just for information: New target wakeup time

`13:08:48 Next wakeup 2019-09-04T13:13:33`

Based on runtime and the error in the last loop a new sleeping time will be calculated. This will be multiplied with the deepsleep_slip and ideally the device will wake up at the time above.

`13:08:48 Sleeptime 285 sec, deepsleep_slip 10257`