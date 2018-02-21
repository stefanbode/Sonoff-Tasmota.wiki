This fork support and is tested with MQTT TLS encryption. To ensure proper connect the Fingerprint MUST match. Otherwise the ESP8266 will not connect to the broker.

To get the right fingerprint from you MQTT broker execute the following command on your MQTT Server

openssl s_client -connect localhost:8883 < /dev/null 2>/dev/null | openssl x509 -fingerprint -noout -in /dev/stdin