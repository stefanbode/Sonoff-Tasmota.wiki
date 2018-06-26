If working with vales or with a rollershutter the device will work only if connecting to TWO relays. The tricky part is, that these two relays mustn't be ON at the same time but can be OFF at the same time. If switching one relay to ON the corresponding replay must be securely switched OFF before.

TASMOTA already support a Interlock functionality that ensures that only ONE relay is ON and all others are off. 

I introduced a new SetOption31 that enhances the SetOption14. Both must be set. In this case all relays get grouped in groups of TWO. Therefore with 8 relays you have 4 groups.

All relays can be controlled with PULSETIME on top of it. At the end of PULSETIME both relays are OFF again. If you manually change the relays during PULSETIME the interlock maintain stable. 

Please keep in mind:
* PULSETIME on relay1 = 20 seconds
* Switch ON relay1
* During PULSETIME switch ON relay2. This will toggle relay1 to OFF
* After PULSETIME there will be sent and OFF signal to relay1. This will cause relay2 to switch OFF, too. This is a side effect.