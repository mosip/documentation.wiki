### JavaFX

In Order to run Registration Application, we need to have Java and JavaFX (Currently Registration client provides embedded JRE which includes JavaFX). From Java 1.8.X version JavaFX will be available embedded with Java.

**Prerequisite**

```
1. Mac-Address (Ethernet) and Host name of the system should mapped to the user_center in the master data (machine_master table).
2. User Id has to be there according to the mac-address and center.
3. Credentials should be saved in LDAP.
4. Set the environment variable under System Variables

For example, 

variable Name = mosip.host.name

variable Value = {environment}.mosip.io

variable Value = dev.mosip.io


```


**Steps**

1.Download the Registration-client application


```
https://devops.mosip.io/artifactory/libs-release/io/mosip/registration/registration-client/{version}/mosip-sw-{version}.zip
```

For example, 

```
https://devops.mosip.io/artifactory/libs-release/io/mosip/registration/registration-client/1.0.5/mosip-sw-1.0.5.zip
```


2. Extract the zip :

```
mosip-sw-{version}.zip
```

For example, 

```
mosip-sw-1.0.6.zip
```

3. Run the run.bat file in extracted mosip-sw-{version}.zip folder.

_**Dependencies:**_

Following services should be up and running, 

https://github.com/mosip/commons/tree/master/kernel/kernel-syncdata-service

https://github.com/mosip/commons/tree/master/kernel/kernel-auth-service

To setup the Registration Client, refer https://github.com/mosip/documentation/wiki/Registration-Client-Setup 