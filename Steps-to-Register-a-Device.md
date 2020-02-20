Register device steps for the devices :
1. Fingerprint Slap scanner
2. IRIS
3. Camera

Pre-Requisite :
Devices need to be registered in the computer using client application and otp for registering the devices.

Using the MosipClient.exe application get the Device Specification info. without this specification info it is not possible to register the devices, once the Device Specification info is there use the following steps to register the devices into MOSIP system :

1. Get Device Specification - Open MosipClient.exe and click on the device info -> you would get all the required info of the devices: Fingerprint Slap scanner, IRIS, Camera for registration : 

![device-register1](_images/register_devices/devicedetails.jpg)

2. Create Device Specification - if data of these devices are not available in device_spec table, use this api and add the device specification to device_spec table.
https://github.com/mosip/documentation/wiki/Device-APIs#post-devicespecifications

3. Create Device - if data of these devices are not available in device_master table, use this api and add the device specification to device_master table.
https://github.com/mosip/documentation/wiki/Device-APIs#post-devices

4. Map Center to Device - Once data of these devices are available in device_master, use this api to map center to device
https://github.com/mosip/documentation/wiki/Registration-Center-APIs#registration-center-device-api

5. Create Device Provider - if data of the device provider is not available in device_provider table, use this api and add the device provider details to device_provider table.
https://github.com/mosip/documentation/wiki/Device-Management#post-deviceprovider