If working with vales or with a rollershutter the device will work only if connecting to TWO relays. The tricky part is, that these two relays mustn't be ON at the same time but can be OFF at the same time. If switching one relay to ON the corresponding replay must be securely switched OFF before.

TASMOTA already support an Interlock functionality that ensures that only ONE relay is ON and all others are off. 

I introduced a new **SetOption81** that enhances the **SetOption14**. Both must be set. In this case, all relays get grouped in groups of TWO. Therefore with 8 relays, you have 4 groups. Instead of using **SetOption81** you can also define **bucketsize** to any value greater than 1 to define the size of the group.

You can exclude and include relays from the INTERLOCK. Default all relays defined will be part of the interlocking game. Anyhow you can set **INTERLOCKMASK = 111100** to define that relay 3,4 and 5,6 will be affected by the interlock. All other relays work normally. Trailing 0 must be provided, leading 0 can be left away. Maximum 32 relays supported. e.g. 11001111001111001111001111001100. Normally based on the bucketsize you should have x-times the same value like 111 or 000 for bucketsize=3. Anyhow you can force side-effects, to get one 3-group (R1-R3) and one 2-group (R4,R5) and one independent relay (R6), by defining bucketsize=3 and INTERLOCKMASK=011111. The next picture shows a normal paired INTERLOCK (bucketsize=2) and INTERLOCKMASK=11111111

![Paired Interlock](https://github.com/stefanbode/stefanbode.github.io/blob/master/images/interlock_paired.png) 

To disable the mask and set back ALL relays to the "paired interlock" state set INTERLOCKMASK = 0. (default)

All relays can be controlled with PULSETIME on top of it. At the end of PULSETIME both relays are OFF again. If you manually change the relays during PULSETIME the interlock maintain stable. 

Please keep in mind:
* PULSETIME on relay1 = 20 seconds
* Switch ON relay1
* During PULSETIME switch ON relay2. This will toggle relay1 to OFF
* After PULSETIME there will be sent and OFF signal to relay1. This will cause relay2 to switch OFF, too. This is a side effect.