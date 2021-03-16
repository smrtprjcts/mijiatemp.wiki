# Welcome to the MijiaTemp wiki!

This is an [unofficial Android app](https://play.google.com/store/apps/details?id=com.smrtprjcts.mijiabt&hl=hu&gl=US) for Xiaomi Mijia, ClearGrass, Qinging Bluetooth hygrothermograph devices.
You can use it on a Bluetooth capable Android phone/tablet/tvbox.

## SUPPORTED DEVICES
| Picture| Name | Description|
| - | - | - |
| ![](https://raw.githubusercontent.com/custom-components/ble_monitor/master/pictures/LYWSDCGQ.jpg)  | Xiaomi TH Sensor | Round body, LCD display, broadcasts non-encrypted temperature, humidity and battery level, about 20 broadcasts/minute.|
| ![](https://raw.githubusercontent.com/custom-components/ble_monitor/master/pictures/LYWSD03MMC.jpg)  | Xiaomi TH Sensor 2 | Small square body, LCD display, broadcasts encrypted temperature and humidity once in about 10 minutes and battery level once in an hour with original firmware. |
| ![](https://raw.githubusercontent.com/custom-components/ble_monitor/master/pictures/MHO-C401.jpg) |Xiaomi Alarm Clock | Square body, e-ink display, broadcasts encrypted temperature and humidity once in about 10 minutes and battery level once in an hour.|
| ![](https://raw.githubusercontent.com/custom-components/ble_monitor/master/pictures/LYWSD02.jpeg) | Xiaomi TH Clock | Large slim rectangular body, e-ink display, broadcasts non-encrypted temperature, humidity and battery level (battery level is available with firmware version 1.1.2_0085 and later), about 20 broadcasts/minute.|
| ![](https://raw.githubusercontent.com/custom-components/ble_monitor/master/pictures/MHO-C303.png) |Xiaomi ZenMeasure Clock| Rectangular thick body, e-ink display, broadcasts non-encrypted temperature, humidity and battery level, about 20 broadcasts/minute.|
| ![](https://raw.githubusercontent.com/custom-components/ble_monitor/master/pictures/CGG1.png) | Qingping TH Sensor(s) | Round body, e-ink display, broadcasts temperature, humidity and battery level, about 20 broadcasts/minute. There are two versions, with encryption and without encryption. We expect that you can check which version you have by looking at the back of the sensor. The ones with encryption have a qingping logo at the back, while the ones without encryption don't have any logo.|
| ![](https://raw.githubusercontent.com/custom-components/ble_monitor/master/pictures/CGDK2.png) |Qingping TH Monitor Lite| Round body, LCD display, broadcasts encrypted temperature, humidity and battery level, about 10 broadcasts/minute.|
| ![](https://xiaomi-mi.com/uploads/CatalogueImage/pvm_orig_xiaomi-qikgping-smart-alarm-clock-0010358931599059257_18659_1603649403.jpg)|Qingping Cleargrass CGD1 alarm clock | Square body, LCD display, broadcasts temperature and humidity (once in about 3 minutes?), and battery level (periodicity information is unknown). Encrypted mi and non-encrypted qp broadcasts are available.|
| ![](https://raw.githubusercontent.com/custom-components/ble_monitor/master/pictures/CGP1W.jpg)|Qingping Cleargrass indoor weather station| Square body, LCD display. Broadcasts non-encrypted temperature, humidity, air pressure and and battery level (periodicity information is unknown)
| ![](https://raw.githubusercontent.com/custom-components/ble_monitor/master/pictures/JQJCY01YM.jpg)|Honeywell Formaldehyde Sensor| Square body, OLED display. Broadcasts temperature, humidity, formaldehyde (mg/m³) and battery level, about 50 broadcast/minute|
| ![](https://raw.githubusercontent.com/custom-components/ble_monitor/master/pictures/HHCCJCY01.jpg)| MiFlora plant Sensor| Broadcasts non-encrypted temperature, moisture, illuminance, conductivity, 1 broadcast/minute, no battery info from firmware v3.2.1|
| ![](https://raw.githubusercontent.com/custom-components/ble_monitor/master/pictures/GCLS002.png)| VegTrug Grow Care Garden| Similar to Miflora |
| ![](https://raw.githubusercontent.com/custom-components/ble_monitor/master/pictures/HHCCPOT002.jpg)| FlowerPot, RoPot| Broadcasts non-encrypted moisture and conductivity, 2 readings per minute, no battery info from firmware v1.2.6.

## FEATURES
* show real-time temperature/humidity/battery(/moisture/illuminanance/conductivity) values in list/chart/widget
* save the values into local database 
* show these database saved values in chart
* sync device history values to database (Pro exclusive, only supported devices)
* sync and read the time with the supported sensors
* fetch the stored values from the supported sensors
* set offset values to fix device inaccuracies
* alarm if temperature/humidity/battery above/below the configured threshold values (Pro version exclusive)
* remote reporting into your free [ThingSpeak](https://thingspeak.com/) cloud account
* Kustom KWGT widget creator support for unique widgets. Widgets have the values you want and look as you like (Pro version exclusive)

### Trial: 
 - after one week trial the app only works with purchased 'ThingSpeak Integration' (available in app)
 - after one week trial the widget only works witn Pro version

### Alarm types (Pro version exclusive)
* Local notification
* E-mail
* Pushover service to receive instant push notifications on your clients 
* Pushbullet services to receive instant push notifications on your clients 

### ThingSpeak
You can check the values from browser or with 3rd party apps far away from the sensors and/or integrate it to IFTTT automatization system.
You can use it private or public way like [these](https://thingspeak.com/channels/public) ones.
