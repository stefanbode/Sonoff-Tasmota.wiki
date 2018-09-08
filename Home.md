Welcome to the wiki of this mod. You will find the related pages here on the right.

This mod includes the following changes:

* DeepSleep support up to 136 Years (deepsleep=xxx [sec]). Support also 1day or more deepsleep. Just define deepsleep e.g. 1 day = 86400. (wakes up every hour for <0.3 seconds until time reached. just set deepsleep through serial or MQTT to a value in sec from 10 - 4.294.967.295 (136 Years :-))
* Improved Startuptime incl TLS MQTT and measurement in <9 sek
* Support for I2C 8-channel DIO extension board PCF-8574 (large extension to support 32 relays and pulsetimers on 8 relays (can be changed by changing constant MAX_PULSETIMER).
* Support CHIRP moisture sensor.
* Report total UPTIME (seconds) between two deepsleep cycle. This allows to see uptime, even if connect was not successfull or there was a reboot. Using RTC memory to ensure correct uptime
* Added support of "counterdevider[1..MAX_COUNTERS]" (serial and MQTT command), to count only the 1 count every counterdeviderX impulses (max 65.000 impulses = 1 count, default 1s).
* Added Support for Shutter use-Case. In this case, two relays are paired into one switch. Based on the value on the first relay the second relay will set automatically. Use Setoption14, Setoption81 and setoption80 to set it. See [Wiki](https://github.com/stefanbode/Sonoff-Tasmota/wiki/Shutter-blinds-working-with-two-relays)
* Added support for Switches to control the shutter
* Added support for momentary motors that only need a pulse to start/stop (pulsetime=5 on both relays)
* Added support for non-linear opening. This takes care that on shutters, in the beginning, the holes are first opening before the lower part of the shutter begin to move.
* Added support for up to 4 shutters with 8 relays and switches for ONE ESP8266
* Added support to wire shutters in a short-circuit save the configuration. If you do not believe the software INTERLOCK functionality. Wall buttons/switches work differently in this configuration. Not straightforward, but great if you just want to controll it with web and/or MQTT commands.
* Changed the timeduration calculation to real time. This ensure that network or other services do not anymore impact the runtime of the motor. Before the shutter was operating longer than defined depending on several factors. Typically 1-5 seconds.
* Added general support for interlock mode. Any number of relays can be joined to an interlock group. Use BUCKETSIZE to define the size of the group. All relays will be added to groups. To exclude relays the INTERLOCKMASK can be used to create special use cases an benefits from side effects. For example 8 relays and BUCKETSIZE 3 will create 3 groups. The last one will only have two relays. 