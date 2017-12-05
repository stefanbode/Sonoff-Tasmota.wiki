CHIRP is an open source project for an I2C based capacitive moisture sensor. You can buy the circuit board for ~12 USD https://www.tindie.com/products/miceuz/i2c-soil-moisture-sensor/ . There is only ONE CHIRP sensor per I2C bus possible right now.

![CHIRP](https://cdn.tindiemedia.com/images/resize/9WzdF_Yvvntas1_d1gF5ih-__PI=/full-fit-in/2400x1600/smart/4974/products/2015-10-26T14%3A22%3A55.624Z-DSC01306.JPG)

The sensor support following values:
* Moisture       : 1..1024 (only relative values without any meaning)
* Light          : 1..65535 (only relative values without any meaning, don't work on my sensor currently.)
* Temperature    : °C

The values will be reported in MQTT via:

`12:30:37 MQT: hm/status/ESP_0BE3A2/SENSOR = {"Time":"2017-12-05T12:30:37", "Analog0":3, "CHIRP":{"Light":65535, "Moisture":622, "Temperature":21.9}, "TempUnit":"C"}`

If present and found the device will be reported at address 0x20

`12:33:43 MQT: hm/status/ESP_0BE3A2/RESULT = {"I2CScan":"Device(s) found at 0x20"}`




