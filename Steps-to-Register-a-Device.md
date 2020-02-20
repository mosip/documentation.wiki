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

6. Create Mosip Device Service(MDS) - if data of the Mosip Device Service is not available in mosip_device_service table, use this api and add the Mosip Device Service to mosip_device_service table
https://github.com/mosip/documentation/wiki/Device-Management#post-mosipdeviceservice

7. Register Device - if data of the Device is not available in registered_device_master table then, use this api and steps to add the Device to registered_device_master table

7A) Take the below device details "as is" from reg device info from mosipclient.exe and do base64encode on it

{
              "serialNo": "987452348",
              "deviceProvider": "SYNCBYTE_MANTRA",
              "deviceProviderId": "SYNCBYTE.MC01A_MANTRA01A",
              "make": "MC01ALAWJD",
              "model": "SMIDCLUYTO",
              "dateTime": "2020-01-13T07:20:42.195Z",
              "type": "Fingerprint",
              "subType": "Single"
}

7B) Go to -> https://www.base64encode.org/ or any place where we can do base64encode and encode it

then we will get something like below:
 eyJzZXJpYWxObyI6IjE4MDExNjA5OTIiLkejsdofjwkhjhiojlmklmlkCJkZXZpY2VQcm92aWRlciI6IlNZTkNCWVRFIiwiZGV2aWNlUHJvdmlkZXJJZCI6IlNZTkNCWVRFLk1DMDFBIiwibWFrZSI6Ik1DMDFBIiwibW9kZWwiOiJTTUlEQ0wiLCJkYXRlVGltZSI6IjIwMjAtMDEtMTNUMDc6MjA6NDIuMTk1WiIsInR5cGUiOiJGaW5nZXJwcmludCIsInN1YlR5cGUiOiJTaW5nbGUifQ==
 
7C) Go to the request below and put the above in the digital id section below

{
              "deviceId": "lkjsd2343dkfa-d96e-46c8-b147-7Jg5f5d6k99ee",
              "purpose": "REGISTRATION",
              "deviceInfo": {
                             "deviceSubId": "1",
                             "certification": "L0",
                             "digitalId": "eyJzZXJpYWxObyI6IjE4MDExNjA5OTIiLCJkZXZpY2VQcm92aWRlciI6IlNZTkNCWVRFIiwiZGV2aWNlUHJvdmlkZXJJZCI6IlNZTkNCWVRFLk1DMDFBIiwibWFrZSI6Ik1DMDFBIiwibW9kZWwiOiJTTUlEQ0wiLCJkYXRlVGltZSI6IjIwMjAtMDEtMTNUMDc6MjA6NDIuMTk1WiIsInR5cGUiOiJGaW5nZXJwcmludCIsInN1YlR5cGUiOiJTaW5nbGUifQ==",
                             "firmware": "firmware",
                             "deviceExpiry": "2020-01-13T12:50:42.196Z",
                             "timeStamp": "2020-01-13T12:50:42.208Z"
              },
              "foundationalTrustProviderId": ""
}

other values given to the above request come from here:
-----------------------------------------------------
"deviceSubId": "1",--there is no validation, we can give 1,2 or 3 or somevalue
"certification": "L0", --we are supportng L0 devices as of now, so the value is L0
"firmware": "firmware", -- take this from device of the vendor
"deviceExpiry": "2020-01-13T12:50:42.196Z",--the format should be the same as shown here, and it should be future timestamp
"timeStamp": "2020-01-13T12:50:42.208Z" --this should be current timestamp

7D) Go to base64 encoder here-> https://www.base64encode.org/  -> give the above thing and encode it -> it will come as shown below -> 

ewogICAgICAgICAgICAgICJkZXZpY2VJZCI6ICIzZWM2ZTViYS1kOTZlLTQ2YzgtYjE0Ny03YTNmZDNmMDg5ZWUiLAogICAgICAgICAgICAgICJwdXJwb3NlIjogIlJFR0lTVFJBVElPTiIsCiAgICAgICAgICAgICAgImRldmljZUluZm8iOiB7CiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgImRldmljZVN1YklkIjogIjEiLAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICJjZXJ0aWZpY2F0aW9uIjogIkwwIiwKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAiZGlnaXRhbElkIjogImV5SnpaWEpwWVd4T2J5STZJakU0TURFeE5qQTVPVElpTENKa1pYWnBZMlZRY205MmFXUmxjaUk2SWxOWlRrTkNXVlJGSWl3aVpHVjJhV05sVUhKdmRtbGtaWEpKWkNJNklsTlpUa05DV1ZSRkxrMURNREZCSWl3aWJXRnJaU0k2SWsxRE1ERkJJaXdpYlc5a1pXd2lPaUpUVFVsRVEwd2lMQ0prWVhSbFZHbHRaU0k2SWpJd01qQXRNREV0TVROVU1EYzZNakE2TkRJdU1UazFXaUlzSW5SNWNHVWlPaUpHYVc1blpYSndjbWx1ZENJc0luTjFZbFI1Y0dVaU9pSlRhVzVuYkdVaWZRPT0iLAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICJmaXJtd2FyZSI6ICJmaXJtd2FyZSIsCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgImRldmljZUV4cGlyeSI6ICIyMDIwLTAxLTEzVDEyOjUwOjQyLjE5NloiLAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICJ0aW1lU3RhbXAiOiAiMjAyMC0wMS0xM1QxMjo1MDo0Mi4yMDhaIgogICAgICAgICAgICAgIH0sCiAgICAgICAgICAgICAgImZvdW5kYXRpb25hbFRydXN0UHJvdmlkZXJJZCI6ICIiCn0=

7E) Now take the above and put it in the device data which is part of the swagger request shown below :
 
 master data swagger url  -> https://qa.mosip.io/v1/masterdata/swagger-ui.html#/Registered%20Device/signedRegisteredDeviceUsingPOST

API name and details:
Registered Device -> Registered Device Controller
POST /registereddevices  signedRegisteredDevice

for direct url for postman we can use this url: https://qa.mosip.io/v1/masterdata/registereddevices

But in order to run this api, first run the authmanager api and generate the token.


 {
  "id": "string",
  "metadata": {},
  "request": {
    "deviceData": "ewogICAgICAgICAgICAgICJkZXZpY2VJZCI6ICIzZWM2ZTViYS1kOTZlLTQ2YzgtYjE0Ny03YTNmZDNmMDg5ZWUiLAogICAgICAgICAgICAgICJwdXJwb3NlIjogIlJFR0lTVFJBVElPTiIsCiAgICAgICAgICAgICAgImRldmljZUluZm8iOiB7CiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgImRldmljZVN1YklkIjogIjEiLAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICJjZXJ0aWZpY2F0aW9uIjogIkwwIiwKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAiZGlnaXRhbElkIjogImV5SnpaWEpwWVd4T2J5STZJakU0TURFeE5qQTVPVElpTENKa1pYWnBZMlZRY205MmFXUmxjaUk2SWxOWlRrTkNXVlJGSWl3aVpHVjJhV05sVUhKdmRtbGtaWEpKWkNJNklsTlpUa05DV1ZSRkxrMURNREZCSWl3aWJXRnJaU0k2SWsxRE1ERkJJaXdpYlc5a1pXd2lPaUpUVFVsRVEwd2lMQ0prWVhSbFZHbHRaU0k2SWpJd01qQXRNREV0TVROVU1EYzZNakE2TkRJdU1UazFXaUlzSW5SNWNHVWlPaUpHYVc1blpYSndjbWx1ZENJc0luTjFZbFI1Y0dVaU9pSlRhVzVuYkdVaWZRPT0iLAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICJmaXJtd2FyZSI6ICJmaXJtd2FyZSIsCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgImRldmljZUV4cGlyeSI6ICIyMDIwLTAxLTEzVDEyOjUwOjQyLjE5NloiLAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICJ0aW1lU3RhbXAiOiAiMjAyMC0wMS0xM1QxMjo1MDo0Mi4yMDhaIgogICAgICAgICAgICAgIH0sCiAgICAgICAgICAgICAgImZvdW5kYXRpb25hbFRydXN0UHJvdmlkZXJJZCI6ICIiCn0="
  },
  "requesttime": "2018-12-10T06:12:52.994Z",
  "version": "string"
}

7F) Once the above thing is done, it is going be appear in the table: registered_device_master

now 
select * from registered_device_master where code in ('give here the device id');

7G) when the above request is sent, response received would be something like this:

Response : 

{
    "id": "string",
    "version": "string",
    "responsetime": "2020-01-13T07:25:29.764Z",
    "metadata": null,
    "response": "eyJhbGciOiJSUzI1NiIsInR5cGUiOiJKV1MifQ==.eyJzdGF0dXMiOiJSRUdJU1RFUkVEIiwiZGlnaXRhbElkIjoiZXlKelpYSnBZV3hPYnlJNklqRTRNREV4TmpBNU9USWlMQ0prWlhacFkyVlFjbTkyYVdSbGNpSTZJbE5aVGtOQ1dWUkZJaXdpWkdWMmFXTmxVSEp2ZG1sa1pYSkpaQ0k2SWxOWlRrTkNXVlJGTGsxRE1ERkJJaXdpYldGclpTSTZJazFETURGQklpd2liVzlrWld3aU9pSlRUVWxFUTB3aUxDSmtZWFJsVkdsdFpTSTZJakl3TWpBdE1ERXRNVE5VTURjNk1qQTZOREl1TVRrMVdpSXNJblI1Y0dVaU9pSkdhVzVuWlhKd2NtbHVkQ0lzSW5OMVlsUjVjR1VpT2lKVGFXNW5iR1VpZlEiLCJkZXZpY2VDb2RlIjoiOGNkNDI4NjQtMmNkYy00MDY3LThkMTEtNDBiMjVmZjhjNzYwIiwiZW52IjoibG9jYWwiLCJ0aW1lU3RhbXAiOiIyMDIwLTAxLTEzVDEyOjU1OjI5LjkxOFoifQ==.dkd3Mlo2TStDT2JpM1lHY2Q1OFNJRkJ6T0E5bFZ6dUFlZnN3NHhQZzEzWE42LzAvWVZ6Qm0yNnpmZXFPRXdmWHNKQUN4aC9QNExuM2RHcjhSR2diZjEvRXgwNktCOEhhbEM1VjhPMFh4VGxmK3ZSZFlJeTZhbFh0cS8rY0s0VjRSYUpHYjVDL2kweHdzMFF3bHh0UEo4cFIvbnVrb1d5dzNNTmRDSkNZaVlGSkxVUUpKbnhyaEtYR3dvM1ZlcVNkaEYrMStjS1ZpSzFWSlQ5OHFsMjFhTUp0MGd4Wko1Rzg5V0lSbi9yTnU1Slg1N0c0dnNya1JhN3JEUURsNDI5dEdkT3RYYVJYK3dOb0FESmI5V0psOFlLOW5hUFkyNExkZ3FkOXRydEw2VUoyaTc5ek1Qclk0cjhIQWFQaXlxc0REQmRPVFdhanN5VmhOODFuU0JCQ0tBPT0=",
    "errors": null
}

there are three parts response:

<header>
eyJhbGciOiJSUzI1NiIsInR5cGUiOiJKV1MifQ== 

<payload>
.eyJzdGF0dXMiOiJSRUdJU1RFUkVEIiwiZGlnaXRhbElkIjoiZXlKelpYSnBZV3hPYnlJNklqRTRNREV4TmpBNU9USWlMQ0prWlhacFkyVlFjbTkyYVdSbGNpSTZJbE5aVGtOQ1dWUkZJaXdpWkdWMmFXTmxVSEp2ZG1sa1pYSkpaQ0k2SWxOWlRrTkNXVlJGTGsxRE1ERkJJaXdpYldGclpTSTZJazFETURGQklpd2liVzlrWld3aU9pSlRUVWxFUTB3aUxDSmtZWFJsVkdsdFpTSTZJakl3TWpBdE1ERXRNVE5VTURjNk1qQTZOREl1TVRrMVdpSXNJblI1Y0dVaU9pSkdhVzVuWlhKd2NtbHVkQ0lzSW5OMVlsUjVjR1VpT2lKVGFXNW5iR1VpZlEiLCJkZXZpY2VDb2RlIjoiOGNkNDI4NjQtMmNkYy00MDY3LThkMTEtNDBiMjVmZjhjNzYwIiwiZW52IjoibG9jYWwiLCJ0aW1lU3RhbXAiOiIyMDIwLTAxLTEzVDEyOjU1OjI5LjkxOFoifQ==.

<signature>
dkd3Mlo2TStDT2JpM1lHY2Q1OFNJRkJ6T0E5bFZ6dUFlZnN3NHhQZzEzWE42LzAvWVZ6Qm0yNnpmZXFPRXdmWHNKQUN4aC9QNExuM2RHcjhSR2diZjEvRXgwNktCOEhhbEM1VjhPMFh4VGxmK3ZSZFlJeTZhbFh0cS8rY0s0VjRSYUpHYjVDL2kweHdzMFF3bHh0UEo4cFIvbnVrb1d5dzNNTmRDSkNZaVlGSkxVUUpKbnhyaEtYR3dvM1ZlcVNkaEYrMStjS1ZpSzFWSlQ5OHFsMjFhTUp0MGd4Wko1Rzg5V0lSbi9yTnU1Slg1N0c0dnNya1JhN3JEUURsNDI5dEdkT3RYYVJYK3dOb0FESmI5V0psOFlLOW5hUFkyNExkZ3FkOXRydEw2VUoyaTc5ek1Qclk0cjhIQWFQaXlxc0REQmRPVFdhanN5VmhOODFuU0JCQ0tBPT0=



Response follows the JWT format :

7H)         Header : 

eyJhbGciOiJSUzI1NiIsInR5cGUiOiJKV1MifQ==.

Decoded : 

{
              "alg": "RS256",
              "type": "JWS"
       }

7I)          Pay load : 

eyJzdGF0dXMiOiJSRUdJU1RFUkVEIiwiZGlnaXRhbElkIjoiZXlKelpYSnBZV3hPYnlJNklqRTRNREV4TmpBNU9USWlMQ0prWlhacFkyVlFjbTkyYVdSbGNpSTZJbE5aVGtOQ1dWUkZJaXdpWkdWMmFXTmxVSEp2ZG1sa1pYSkpaQ0k2SWxOWlRrTkNXVlJGTGsxRE1ERkJJaXdpYldGclpTSTZJazFETURGQklpd2liVzlrWld3aU9pSlRUVWxFUTB3aUxDSmtZWFJsVkdsdFpTSTZJakl3TWpBdE1ERXRNVE5VTURjNk1qQTZOREl1TVRrMVdpSXNJblI1Y0dVaU9pSkdhVzVuWlhKd2NtbHVkQ0lzSW5OMVlsUjVjR1VpT2lKVGFXNW5iR1VpZlEiLCJkZXZpY2VDb2RlIjoiOGNkNDI4NjQtMmNkYy00MDY3LThkMTEtNDBiMjVmZjhjNzYwIiwiZW52IjoibG9jYWwiLCJ0aW1lU3RhbXAiOiIyMDIwLTAxLTEzVDEyOjU1OjI5LjkxOFoifQ==

Decoded : 

{
  "status": "REGISTERED",
  "digitalId": "eyJzZXJpYWxObyI6IjE4MDExNjA5OTIiLCJkZXZpY2VQcm92aWRlciI6IlNZTkNCWVRFIiwiZGV2aWNlUHJvdmlkZXJJZCI6IlNZTkNCWVRFLk1DMDFBIiwibWFrZSI6Ik1DMDFBIiwibW9kZWwiOiJTTUlEQ0wiLCJkYXRlVGltZSI6IjIwMjAtMDEtMTNUMDc6MjA6NDIuMTk1WiIsInR5cGUiOiJGaW5nZXJwcmludCIsInN1YlR5cGUiOiJTaW5nbGUifQ",
  "deviceCode": "8cd42864-2cdc-4067-8d11-40b25ff8c760",
  "env": "local",
  "timeStamp": "2020-01-13T12:55:29.918Z"
}

7J) Digital Id: 

              Digital Id will be unsigned and will be base64 encoded.

eyJzZXJpYWxObyI6IjE4MDExNjA5OTIiLCJkZXZpY2VQcm92aWRlciI6IlNZTkNCWVRFIiwiZGV2aWNlUHJvdmlkZXJJZCI6IlNZTkNCWVRFLk1DMDFBIiwibWFrZSI6Ik1DMDFBIiwibW9kZWwiOiJTTUlEQ0wiLCJkYXRlVGltZSI6IjIwMjAtMDEtMTNUMDc6MjA6NDIuMTk1WiIsInR5cGUiOiJGaW5nZXJwcmludCIsInN1YlR5cGUiOiJTaW5nbGUifQ

    Decoded : 
   {
              "serialNo": "1801160992",
              "deviceProvider": "SYNCBYTE",
              "deviceProviderId": "SYNCBYTE.MC01A",
              "make": "MC01A",
              "model": "SMIDCL",
              "dateTime": "2020-01-13T07:20:42.195Z",
              "type": "Fingerprint",
              "subType": "Single"
   }

7K)           Signed Response : 
Signed response from signature api 
dkd3Mlo2TStDT2JpM1lHY2Q1OFNJRkJ6T0E5bFZ6dUFlZnN3NHhQZzEzWE42LzAvWVZ6Qm0yNnpmZXFPRXdmWHNKQUN4aC9QNExuM2RHcjhSR2diZjEvRXgwNktCOEhhbEM1VjhPMFh4VGxmK3ZSZFlJeTZhbFh0cS8rY0s0VjRSYUpHYjVDL2kweHdzMFF3bHh0UEo4cFIvbnVrb1d5dzNNTmRDSkNZaVlGSkxVUUpKbnhyaEtYR3dvM1ZlcVNkaEYrMStjS1ZpSzFWSlQ5OHFsMjFhTUp0MGd4Wko1Rzg5V0lSbi9yTnU1Slg1N0c0dnNya1JhN3JEUURsNDI5dEdkT3RYYVJYK3dOb0FESmI5V0psOFlLOW5hUFkyNExkZ3FkOXRydEw2VUoyaTc5ek1Qclk0cjhIQWFQaXlxc0REQmRPVFdhanN5VmhOODFuU0JCQ0tBPT0=