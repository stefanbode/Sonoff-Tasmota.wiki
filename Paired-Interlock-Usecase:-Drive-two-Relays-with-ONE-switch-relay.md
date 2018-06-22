If working with vales or with a rollershutter the device will work only if connecting to TWO relays. The tricky part is, that these two relays must work always inversed. Depending on the state of Relay 1 relay 2 must do the opposite.

TASMOTO already support a Interlock functionality that ensures that only ONE relay is ON and all others are off. But it is also allowed that ALL relays are off. Therfore you cannot move the shutter up and down with ONE switch.

I introduced a new SetOption31 that enhances the SetOption14. Both must be set. In this case all relays get grouped in groups of TWO. Therefore with 8 relays you have 4 groups.

Relay 1,3,5,7 can be controlled normally also with options like pulsetime. Relay 2,4,6,8, in this case, are ALWAYS slaves and cannot be controlled.