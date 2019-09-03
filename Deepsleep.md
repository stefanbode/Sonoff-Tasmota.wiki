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