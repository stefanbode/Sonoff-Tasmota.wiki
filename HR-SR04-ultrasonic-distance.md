Adding support for HR-SR04 Ultrasonic distance sensor.

The sensor itself is very noisy. This means, that there are quite large differences (~30%) in measurement and even a repeated measurement and average does not help to get a better value.

UPDATE: I changed some measuring methods and timing durign measurement. Now the measurement is quite stable also after a deepsleep reboot. Anyhow you can leave the MAX_DEVIATION_BETWEEN_MEASURES to default, if you expect not more than 0.1mm change between two measurements.

Typical time measurement
```
10:58:19 HS-SR04: Start measurement: Trig: 12 Echo: 14
10:58:19 HS-SR04 In Duration: 4198.00
10:58:19 HS-SR04 In Duration: 4302.00
10:58:19 HS-SR04 In Duration: 5038.00
10:58:19 HS-SR04 In Duration: 4050.00
10:58:19 HS-SR04 In Duration: 4073.00
10:58:19 HS-SR04 In Duration: 3129.00
10:58:19 HS-SR04 In Duration: 4026.00
10:58:19 HS-SR04 In Duration: 3916.00
10:58:19 HS-SR04 In Duration: 3357.00
10:58:19 HS-SR04 In Duration: 3994.00
10:58:19 HS-SR04: Max Distance: 66.84
```
Therefore there is a hardcoded limit, that defines the maximum difference between two measurements. This can be changed, if required: MAX_DEVIATION_BETWEEN_MEASURES in xsns_xx_HC-SR04.ino.
(default = + - 0.1mm )
