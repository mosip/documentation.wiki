Register device steps for the devices :
1. Fingerprint Slap scanner
2. IRIS
3. Camera

Pre-Requiste :
Connect the devices to the computer and register them using the otp.

Using the client application get the device info.
1) Open MosipClient.exe and click on the device info -> you would get all the required info of the devices: Fingerprint Slap scanner, IRIS, Camera for registration : 

![device-register1](_images/register_devices/devicedetails.jpg)

2) if data of these devices are not available in device_spec table, use this api and add the device spec.
https://github.com/mosip/documentation/wiki/Device-APIs#post-devicespecifications
