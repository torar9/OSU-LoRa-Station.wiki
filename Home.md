# Basic
This repository contains HW schematics and functional SW of measuring station based on Adafruit feather 32u4 dev kit with integrated LoRa transceiver RFM95.
# SW basics
This project is using [arduino-lmic](https://github.com/mcci-catena/arduino-lmic) library for communication over LoRaWAN protocol using [TTN](https://www.thethingsnetwork.org/) (The Things Network) which provides necessary network infrastructure for LoRa IoT devices.

Current project configuration is set to support following modules/sensors: 
* Sensirion SPS30 - Optical air quality sensor, 
* HTU21DF - sensor of temperature and humidity, 
* MAX31865 - high precision resistance to digital convertor for precise measurement of temperature using pt1000 - platinum thermistor.

Following libraries are being used within the project:
* [MCCI LoRaWAN LMIC library](https://github.com/mcci-catena/arduino-lmic)
* [sensirion-sps](https://github.com/Sensirion/arduino-sps)
* [Adafruit Unified Sensor](https://github.com/adafruit/Adafruit_Sensor)
* [Adafruit HTU21DF](https://github.com/adafruit/Adafruit_HTU21DF_Library)
* [Adafruit MAX31865 (only reference station)](https://github.com/adafruit/Adafruit_MAX31865)

## Project build and configuration
This project is using [Platformio](https://platformio.org/). Platformio is an open-source ecosystem for embedded development. You can easily download Platformio as a visual code extension.

You just need to download this repository, extract and import project within visual code:
![image](https://github.com/user-attachments/assets/a1888e10-0a99-450b-a583-b758153f2808)

Add existing project and select folder containing platformio.ini file
![image](https://github.com/user-attachments/assets/6a323187-7153-4d0b-a066-fcf256cf14f6)

Next open project
![image](https://github.com/user-attachments/assets/3e98fc1c-34d5-413e-8e3e-37fdae58cf78)

## Project structure:
* src/config.hpp - contains configurations macros
* src/main.cpp - contains main functionality
* platformio.init - main project configuration, contains library dependencies, compilation flags etc.

![image](https://github.com/user-attachments/assets/b59c28d4-031f-4308-92e7-96e64e18e931)
## Compilation
Measuring station can be compiled as either reference or normal station. Whatever or not reference station is used depends on value of macro REFERENCE found in config.hpp.

Reference station supports only temperature measurement using PT1000. Normal station supports HTU21DF and Sensirion SPS30 but does not support PT1000.

In case of debugging, macro DEBUG shall be enabled for serial output into the console. In case of release binary, this macro should never be enabled.
 
## Behavior
After powering up the station, void setup() is being called first. Setup() function is used for initializing SW modules and connected sensors.

After setup() function is finished, void loop() is called, this functions contains call to function os_runloop_once(). This function is responsible for activating functionality within the LMIC library.

**NOTE: loop() function shall not contain any heavy logic as LMIC library is very sensitive to timing issues.**

Following callout functions are available:
* void event_callback(void *pUserData, ev_t ev) - This functions is main handler of events including setup for next round of transimision.
* void do_send(osjob_t *j) - Main handler of data transmission to gateway (TX).
* void rx_callback(void *pUserData, u1_t port, const u1_t *pMessage, size_t nMessage) - Main handler of received data (RX) from TTN.
 
# TTN setup
Register/login to [TTN](https://www.thethingsnetwork.org/) and access console. Within the console you need to create new application under which devices will be registered.

## device registration
In order to create new device, you need to manually specify these settings:

NOTE: It is important to select correct bandwidth and LoRaWAN specification. Otherwise end device might not function properly or not at all.

![image](https://github.com/user-attachments/assets/ae54efe8-5d71-4540-ba99-cf7c749acaca)

Advanced settings:

![image](https://github.com/user-attachments/assets/ff9f82c9-b681-4ece-8a82-b9c768a03fdc)

Under advanced settings, ABP activation method needs to be selected together with Class A. 
Also it is recommended to check "skip registration on Join Server" for development purposes.

Inside code following structures needs to be filled for each device:

![image](https://github.com/user-attachments/assets/268a0e89-d707-4fe7-9d49-6edbfd55d4e0)

These values can be found in TTN under device settings:

![image](https://github.com/user-attachments/assets/1e068e06-32f5-4cad-9464-0e27b25957b9)


## Payload formatter

Following uplink payload [formatter](https://github.com/torar9/LoRaWAN-measuring-station/blob/main/docs/payload_formatter.js) needs to be setup for application/end device. This will transform payload (raw bytes) received from end device to meaningful format for further processing on user server.

## API keys

In order to access data from user server you need to setup access through API keys:

![image](https://github.com/user-attachments/assets/92935a1e-fd21-4323-a17c-6f9b58d64cde)


Copy private key and store it secretly for future use.

![image](https://github.com/user-attachments/assets/8971a6b1-f3b7-44a8-8807-a687d77f59d4)

## Server - TTN integration
TTN supports various methods of getting data from end devices to server:

![image](https://github.com/user-attachments/assets/253a05f2-7d67-444e-953d-9c8a896ef13f)


# Server setup
Currently Node-RED [flow](https://github.com/torar9/OSU-LoRa-Station/blob/main/docs/node_red_ttn_flow.json) is already prepared for accessing data from TTN trough MQTT protocol.

[Node-RED](https://nodered.org/) offers quick and easy way to connect IoT devices.

The fastest and most convenient way to setup Node-RED is through [Docker-compose](https://nodered.org/docs/getting-started/docker).

I recommend to use [Portainer](https://docs.portainer.io/start/install-ce/server/docker) for container management.

In default configuration Node-RED is accessible on http://[Server-IP]:1880/

Before importing flow you need to install following node-red-contrib-postgresql palette:
![image](https://github.com/user-attachments/assets/1b9b2dec-ea9c-42f3-a125-1614a80f50ff)


After palette is installed you can import flow:

go to  menu -> import and import [.json](https://github.com/torar9/LoRaWAN-measuring-station/blob/main/docs/node_red_adafruit_flow.json) file with flow.

![image](https://github.com/user-attachments/assets/6fe493b4-34aa-46e1-9e42-30cc237e0ed7)

![image](https://github.com/user-attachments/assets/de4c2061-b801-4dce-97d7-9332f29b8cff)

Imported flow:

![image](https://github.com/user-attachments/assets/f806a6cc-b40b-4669-a30f-2f3d524adf29)

Please note that imported flow needs to be configured before usage. TTN login needs to be setup and PostgreSQL database needs to be setup.
Example of PostgreSQL database (in czech) can be found [here](https://github.com/torar9/OSU-LoRa-Station/wiki/Nastaven%C3%AD-serveru-a-instalace).

# hardware

PCB layout:

![image](https://github.com/user-attachments/assets/49d399e8-c881-47d6-9af0-1ce1027a4a14)

Schematics:

![image](https://github.com/user-attachments/assets/3b63f925-fbc9-4d2a-8542-6ef1dae04111)
