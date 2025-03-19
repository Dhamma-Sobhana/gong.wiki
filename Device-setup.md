Devices are set up and managed with balena Cloud.

# General

1. Log in to [balena Cloud](https://dashboard.balena-cloud.com/login).
2. Click on the fleet you want to add a device to.

<img width="1172" alt="image" src="https://github.com/user-attachments/assets/687e084a-4ca9-4018-851e-59d3375db287" />

3. Click _Add device_.

<img width="510" alt="image" src="https://github.com/user-attachments/assets/a6101424-3f92-48a0-a03b-6377bf808c11" />

4. Leave the settings with default values.

<img width="667" alt="image" src="https://github.com/user-attachments/assets/d8c78d35-aae9-4d86-911b-10c71b7ce0ef" />

5. Click _Flash_ or _Download balenaOS_

<img width="289" alt="image" src="https://github.com/user-attachments/assets/655d31f5-d2c6-47bd-bedc-598b365bb48b" />

6. Write the image to a SD card.

7. Insert the SD card into a Raspberry Pi.

8. Connect ethernet and power.

9. Wait about a minute for the device to connect to balena and download its services.

10. Change device configuration, see below.

# Server
There should exist only one active server.

Server is using a real time clock to keep time over reboots. On the fleet the following configuration is set:

Name: `BALENA_HOST_CONFIG_dtoverlay`

Value: `i2c-rtc,ds3231`

No extra configuration is needed as fleet defaults are used.

Check out the [server readme](https://github.com/Dhamma-Sobhana/gong/blob/main/server/README.md) for details about the default configuration.

# Player

## DAC
Players use DAC sound cards for better audio output. Connect this while the device is turned off.

Enable the use of the DAC:

1. Go to _Device configuration_
2. Scroll down to _Custom configuration_
3. Click _Add custom configuration_
4. Name: _BALENA_HOST_CONFIG_dtoverlay_
5. Value: _iqaudio-dacplus_

<img width="632" alt="image" src="https://github.com/user-attachments/assets/8c95a0ec-7879-4ddd-8530-41e68b569bce" />

## Device Variables

Override the fleet variables for the following fields.

<img width="845" alt="image" src="https://github.com/user-attachments/assets/c4a7e21b-350b-4101-b1c2-a4cffb6c8091" />

### NAME
The device name. This name needs to be added to the server configuration _DEVICES_ as well to check device status if does not exist yet.

Example: _female-house-player_

### LOCATIONS
Comma separate locations this player handles.

Example: _student-accommodation_

Other configuration is taken from fleet defaults.

Check out the [player readme](https://github.com/Dhamma-Sobhana/gong/blob/main/player/README.md) for details about the default configuration.

# Remote

## NAME
The device name. This name needs to be added to the server configuration _DEVICES_ as well to check device status if does not exist yet.

Example: _main-house-remote_

Other configuration is taken from fleet defaults.

Check out the [remote readme](https://github.com/Dhamma-Sobhana/gong/blob/main/remote/README.md) for details about the default configuration.