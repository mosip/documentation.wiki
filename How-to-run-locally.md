# Approach to Run The components Locally

### Background

This document is intended for the Open source developers. Before the contribution, the contributor might like to run the components locally. On a high level following technologies are there in MOSIP, please click on the items to refer to the knowledge base of the corresponding technologies you work. 

[1. Springboot](https://github.com/mosip/documentation/wiki/How-to-run-locally#1-springboot)

[2. Vert.x](https://github.com/mosip/documentation/wiki/How-to-run-locally#2-vertx)

[3. Angular](https://github.com/mosip/documentation/wiki/How-to-run-locally#3-angular)

[4. JavaFX](https://github.com/mosip/documentation/wiki/How-to-run-locally#4-javafx)


### 1. Springboot:

In order to run any springboot services, you need the following items,

&nbsp;&nbsp;_a. Auth server_

&nbsp;&nbsp;_b. Config server_

&nbsp;&nbsp;_c. Audit Services_

&nbsp;&nbsp;_d. Database things necessary for the current service_

&nbsp;&nbsp;_e. Optional master data_


Let's go through each one of the item and see how to make them up and running before you start your service. Each item have to be run in the sequential order.

#### a. Auth server

Every service is protected. You must pass the Auth token in the request to access the service. But, to run locally, you can disable this for the ease of development.

**Steps to disable the authorization**

Step i: Start your service with the following run time parameters,

```
java –jar {jar Name} -Dspring.profiles.active=local -Dspring.autoconfigure.exclude[0]=org.springframework.boot.autoconfigure.security.servlet.SecurityAutoConfiguration
```

For example, 
```
java –jar kernel-applicanttype-service.jar -Dspring.profiles.active=local -Dspring.autoconfigure.exclude[0]=org.springframework.boot.autoconfigure.security.servlet.SecurityAutoConfiguration
```

#### b. Config server

All the configuration values are retrieved from the config server. Start the local config server through the following steps,

**Steps to start your local config server**

Step i: Clone the mosip-config-mt to your local machine. For example, clone to "D:\MOSIP\" folder. 

Step ii: Update the urls in application-{spring.profiles.active}.properties to make sure it is hitting the locally running services.

Step iii: Download the kernel config server jar file to your local directory. 

```
https://repo.maven.apache.org/maven2/io/mosip/kernel/kernel-config-server/{version}/kernel-config-server-{version}.jar
```

For example,
```
https://repo.maven.apache.org/maven2/io/mosip/kernel/kernel-config-server/1.0.5/kernel-config-server-1.0.5.jar
```

Step iv: Run the jar use below command. {mosip-config-mt_folder_path} is the path of your cloned mosip-config-mt repository as in the 'Step i'

```
  java -jar -Dspring.profiles.active=native -Dspring.cloud.config.server.native.search-locations=file:{mosip-config-mt_folder_path}/config -Dspring.cloud.config.server.accept-empty=true -Dspring.cloud.config.server.git.force-pull=false -Dspring.cloud.config.server.git.cloneOnStart=false -Dspring.cloud.config.server.git.refreshRate=0 {jarName}
```

For example,

```
  java -jar -Dspring.profiles.active=native -Dspring.cloud.config.server.native.search-locations=file:D:\MOSIP\mosip-config-mt\config -Dspring.cloud.config.server.accept-empty=true -Dspring.cloud.config.server.git.force-pull=false -Dspring.cloud.config.server.git.cloneOnStart=false -Dspring.cloud.config.server.git.refreshRate=0 kernel-config-server-1.0.6.jar
```

Step v: To verify the config-server, hit the below url from browser

```
http://localhost:51000/config/*/{spring.profiles.active}/{spring.cloud.config.label}/{spring.cloud.config.name}-{spring.profiles.active}.properties
```

For example,

```
http://localhost:51000/config/*/local/master/kernel-local.properties
```

NOTE: 
i. The global properties are present in "application-{profile}.properties". For example, "application-local.properties".
ii. The properties for the module will be present in their respective "bootstrap.properties". If you are working on Kernel module, you can find the properties in "kernel-{profile}.properties". For example, "kernel-local.properties".

#### c. Audit Services

Most of the components uses Audit services. If the audit service is not running, the Springboot component will fail. So, it is a must for a Springboot service contributor to run the Audit service, before he start his service. 

**Prerequisite**
a. Config server should be up and running, as mentioned in the previous 'b. Config server' section. 

**Steps to start Audit manager in your local machine**

Step i: Take the code from https://github.com/mosip/commons/tree/master/kernel/kernel-auditmanager-service
  
Step ii: Change the following properties in bootstrap.properties in kernel-auditmanager-service

    spring.cloud.config.uri=http://localhost:51000/config

    spring.profiles.active={profile}

Step iii: Change the following properties in application-{profile}.properties in

    audit_database_url=jdbc:h2:mem:mosip_audit (in case of H2 database)

    audit_database_username={username}

    audit_database_password={password}

    mosip.kernel.masterdata.audit-url=http://localhost:8081/v1/auditmanager/audits

Step iv: Use the H2DB for Audit datbaase. To enable H2 console and for custom Console URL, add following properties in  bootstrap.properties

    spring.h2.console.enabled=true

    spring.h2.console.path=/admin/h2-console/

Step v: Optionally, if you want to open the H2DB console, open the following URL, 

```
http://localhost:{server.port}/{spring.h2.console.path}
```

For example, 
```
http://localhost:8081/admin/h2-console/
```

#### d. Database things necessary for the current service
Almost all the services need some persistence to save the data. Since the developer should not be bothered with the setting up of a RDBMS, in-built H2DB is used. When the contributor starts working on any Springboot module, he shall configure the below properties, 

**Prerequisite**
a. Config server should be up and running, as mentioned in the previous 'b. Config server' section. 

**Steps to start the service with in-built H2DB**
  
Step i: Change the following properties in bootstrap.properties in kernel-auditmanager-service

    spring.cloud.config.uri=http://localhost:51000/config

    spring.profiles.active={profile}

Step ii: Change the following properties in application-{profile}.properties in

    {module_name}_database_url=jdbc:h2:mem:mosip_{module_name} (in case of H2 database)

    {module_name}_database_username={username}

    {module_name}_database_password={password}

Step iii: Use the H2DB for Audit datbaase. To enable H2 console and for custom Console URL, add following properties in  bootstrap.properties

    spring.h2.console.enabled=true

    spring.h2.console.path=/admin/h2-console/

Step iv: Optionally, if you want to open the H2DB console, open the following URL, 

```
http://localhost:{server.port}/{spring.h2.console.path}
```

For example, 
```
http://localhost:8081/admin/h2-console/
```

NOTE: If you are running multiple service, make sure that your H2DB port numbers doesn't collide.

#### e. Optional master data
Master data is optional. But, having this will help you to have the feel that you are working on some real data.

**Prerequisite**
a. Config server should be up and running, as mentioned in the previous 'b. Config server' section. 

**Steps to start the master data service with PostgreSQL DB**

Step i: Install PostgreSQL DB. Reference: https://github.com/mosip/documentation/wiki/Getting-Started#6-installing-external-dependencies 

Step ii: Execute the DDL and DML scripts necessary for the master data. Reference: 

https://github.com/mosip/commons/tree/master/db_scripts/mosip_master/dml 

https://github.com/mosip/commons/blob/master/db_scripts/mosip_master/mosip_master_dml_deploy.sql 

Step iii: Take the code from https://github.com/mosip/commons/tree/master/kernel/kernel-masterdata-service and  configure it to point to the master data DB, which is created in the previous step, in the bootstrap.properties file.

Step iv: Edit the properties for the config server, in the bootstrap.properties file.

Step iv: start the kernel-masterdata-service 


### 2. Vert.x:
Refer the below to start the Vert.x services. Following section refers only the Registration Processor module, in which Vert.x is used. 

_** Running vert.x stages**_

#### &nbsp;&nbsp; a. Introduction:
Registration processor has different modules and each module is a Vert.x stage.
These Vert.x stages can be categorized to two zones
*  DMZ (Demilitarized zone)
*  Secure zone

_Vert.x stages under DMZ zone_
* Packet Receiver
* Camel Bridge

_Vert.x stages under secure zone_
*  Camel Bridge
*  Packet Uploader
*  Packet Validator
*  Quality Check
*  Biometric Authentication stages
*  Osi Validator stage
*  Demodedupe stage
*  Abis Handler stage
*  Abis Middleware stage
*  Bio Dedupe satge
*  Uin Generator stage

#### &nbsp;&nbsp; b. Prerequisite:

Technology wise you need to know Vert.x and camel bridge.
You also need to make sure all the dependent services of these vert.x stage should be up and running.
All the dependent services for these vert.x stages are mentioned below:

* registration-processor-packet-receiver-stage

     *  cryptomanager/decrypt in kernel module should be up and running.
     *  auditmanager/audits in kernel module should be up and running. 

* registration-processor-packet-uploader-stage

     *  cryptomanager/decrypt in kernel.
     *  auditmanager/audits in kernel.

* registration-processor-packet-validator-stage

     *  maserdata in kernel module
     *  idrepository module all services.
     *  auditmanager/audits in kernel module
     *  preregistration/v1/sync/consumedPreRegIds in pre-registration module

* registration-processor-osi-validator-stage

     *  maserdata in kernel module
     *  idrepository module all services.
     *  auditmanager/audits in kernel module
* registration-processor-manual-verification-stage
    *  maserdata in kernel module
    * signature/sign in kernel module
* registration-processor-biometric-authentication-stage
     *  idrepository module all services.
     *  auditmanager/audits in kernel module
* registration-processor-uin-generator-stage
     * uingenerator/uin   in kernel module
     *  idrepository module all services.
     *  auditmanager/audits in kernel module
* registration-processor-printing-stage
     *  idrepository module all services.
     *  auditmanager/audits in kernel module
* registration-processor-demo-dedupe-stage
     *  idrepository module all services.
     *  auditmanager/audits in kernel module

 #### &nbsp;&nbsp; c. Running Vert.x stage:
   For running only one Vert.x stage camel bridge is not required to start, but to run multiple Vert.x stages we need to start camel bridge(DMZ or secure or both) instance(s) to form cluster so that camel can route the message to particular vert.x stage based on event bus address.

_**1)Steps for running dmz vert.x stage**_

	  1.1) Start DMZ camel bridge instance
	      edit the following bootstrap.properties file
              spring.cloud.config.uri=<cloud config uri>
              spring.cloud.config.label=<master branch>
              spring.profiles.active=<environment>
	      eventbus.port=5723
              registration.processor.zone=dmz
            vertx.cluster.configuration=${spring.cloud.config.uri}/*/${spring.profiles.active}/${spring.cloud.config.label}/hazelcast_dmz.xml
	To verify if camel bridge is running you can check for camel routes in the console logs.
        Example:
        Members {size:1, ver:1} [
	Member [127.0.0.1]:5701 - bcb2d38e-331c-49a1-b5a1-b82aa4ee82f0 this
        ]
        2020-02-06 15:27:44,387 [main] INFO [o.a.c.i.DefaultCamelContext].doStartOrResumeRouteConsumers.4034 : Route: 
        packet-reciever-->packet-uploader new route started and consuming from: vertx://packet-receiver-new-bus-out
        2020-02-06 15:27:44,388 [main] INFO [o.a.c.i.DefaultCamelContext].doStartOrResumeRouteConsumers.4034 : Route: 
        packet-reciever-->packet-uploader update route started and consuming from: vertx://packet-receiver-update-bus-out
        2020-02-06 15:27:44,389 [main] INFO [o.a.c.i.DefaultCamelContext].doStartOrResumeRouteConsumers.4034 : Route: 
        packet-reciever-->packet-uploader activated route started and consuming from: vertx://packet-receiver-activated- 
        bus-out
        2020-02-06 15:27:44,390 [main] INFO [o.a.c.i.DefaultCamelContext].doStartOrResumeRouteConsumers.4034 : Route: 
        packet-reciever-->packet-uploader res_update route started and consuming from: vertx://packet-receiver-bus- 
        res_update-out
        2020-02-06 15:27:44,391 [main] INFO [o.a.c.i.DefaultCamelContext].doStartOrResumeRouteConsumers.4034 : Route: 
        packet-reciever-->packet-uploader deactivated route started and consuming from: vertx://packet-receiver- 
        deactivated-bus-out
        2020-02-06 15:27:44,392 [main] INFO [o.a.c.i.DefaultCamelContext].doStartOrResumeRouteConsumers.4034 : Route: 
        packet-reciever-->packet-uploader lost route started and consuming from: vertx://packet-receiver-lost-bus-out
        2020-02-06 15:27:44,393 [main] INFO [o.a.c.i.DefaultCamelContext].start.3186 : Total 6 routes, of which 6 are 
        started
        2020-02-06 15:27:44,394 [main] INFO [o.a.c.i.DefaultCamelContext].start.3197 : Apache Camel 2.23.0 (CamelContext: 
        camel-1) started in 0.967 seconds
	  1.2)start dmz vert.x stage
	      edit the following bootstrap.properties file
              spring.cloud.config.uri=<cloud config uri>
              spring.cloud.config.label=<master branch>
              spring.profiles.active=<environment>
	          registration.processor.zone=dmz
	Then Run the Vert.x stage as java application
	java -jar <far file name>
        To verify if vert.x stage has been started check the console logs.
        Example:
         Members {size:1, ver:1} [
	Member [127.0.0.1]:5701 - d1a41979-46c3-4a36-afbe-b871d420137b this
        ]

        Feb 07, 2020 3:26:23 PM com.hazelcast.core.LifecycleService
        INFO: [127.0.0.1]:5701 [mosip] [3.9.4] [127.0.0.1]:5701 is STARTED
        Feb 07, 2020 3:26:24 PM com.hazelcast.internal.partition.impl.PartitionStateManager
        INFO: [127.0.0.1]:5701 [mosip] [3.9.4] Initializing cluster partition table arrangement...



_**2)Steps for running secure Vert.x stage locally**_

          2.1) Start secure camel bridge instance
	      edit the following bootstrap.properties file
              spring.cloud.config.uri=<cloud config uri>
              spring.cloud.config.label=<master branch>
              spring.profiles.active=<environment>
	      eventbus.port=5722
              registration.processor.zone=secure
              vertx.cluster.configuration=${spring.cloud.config.uri}/*/${spring.profiles.active}/${spring.cloud.config.label}/hazelcast_dmz.xml
        To verify if camel bridge is running you can check for camel routes in the console logs.
        Example:
        Members {size:1, ver:1} [
	Member [127.0.0.1]:5701 - 18fc6bad-3932-4a96-a9a9-2796f31eec2d this
        ]
        ----------------------
        2020-02-07 15:33:00,655 [main] INFO [o.a.c.i.DefaultCamelContext].doStartOrResumeRouteConsumers.4034 : Route: uin- 
        generation-lost-->message-sender-stage-->printing-stage lost route started and consuming from: vertx://uin- 
        generator-lost-bus-out
        2020-02-07 15:33:00,656 [main] INFO [o.a.c.i.DefaultCamelContext].doStartOrResumeRouteConsumers.4034 : Route: 
        manual-verification-lost-->uin-generation lost route started and consuming from: vertx://manual-verification-lost- 
        bus-out
        2020-02-07 15:33:00,657 [main] INFO [o.a.c.i.DefaultCamelContext].doStartOrResumeRouteConsumers.4034 : Route: 
        abis-middleware route-->abis-handler lost route started and consuming from: vertx://abis-middle-ware-lost-bus-out
        2020-02-07 15:33:00,658 [main] INFO [o.a.c.i.DefaultCamelContext].doStartOrResumeRouteConsumers.4034 : Route: 
        packet-uploader-->printing-stage res_reprint route started and consuming from: vertx://packet-uploader- 
        res_reprint-bus-out
        2020-02-07 15:33:00,658 [main] INFO [o.a.c.i.DefaultCamelContext].start.3186 : Total 42 routes, of which 42 are 
        started
        2020-02-07 15:33:00,660 [main] INFO [o.a.c.i.DefaultCamelContext].start.3197 : Apache Camel 2.23.0 (CamelContext: 
        camel-1) started in 1.797 seconds
	2.2)start secure vert.x stage
	      edit the following bootstrap.properties file
              spring.cloud.config.uri=<cloud config uri>
              spring.cloud.config.label=<master branch>
              spring.profiles.active=<environment>
	         registration.processor.zone=dmz
	Then Run the Vert.x stage as java application
	java -jar <far file name>
        To verify if Vert.x stage is running check the console logs
        Example:
        Members {size:2, ver:2} [
	Member [127.0.0.1]:5701 - 18fc6bad-3932-4a96-a9a9-2796f31eec2d
	Member [127.0.0.1]:5702 - 178b67df-0847-4d69-9336-9b2fb03acc17 this
        ]

         Feb 07, 2020 3:43:27 PM com.hazelcast.core.LifecycleService
         INFO: [127.0.0.1]:5702 [mosip] [3.9.4] [127.0.0.1]:5702 is STARTED

_**3)Steps for running both DMZ and secure vert.x stages**_

	  3.1) Start both DMZ and secure camel bridge instance
	       Here we need to run two camel bridge instances.
		   For running camel bridge in DMZ please follow step 1.
		   For running camel bridge in secure please follow step 2.
	  3.2)start Secure and DMZ vert.x stage
	      edit the following bootstrap.properties file
               spring.cloud.config.uri=<cloud config uri>
               spring.cloud.config.label=<master branch>
               spring.profiles.active=<environment>
               registration.processor.zone=dmz

### 3. Angular:

In order to run an Angular application, you need the following prerequisites to be installed,

&nbsp;&nbsp;_a.  Node.js_

&nbsp;&nbsp;_b. Angular CLI_

#### &nbsp;&nbsp;_a. Node.js_

Angular requires Node.js version 10.9.0.

To check your version, run node -v in a terminal/console window.

To get Node.js, go to nodejs.org 

npm package manager

Angular, the Angular CLI, and Angular apps depend on features and functionality provided by libraries that are available as npm packages. To download and install npm packages, you must have an npm package manager.

This setup guide uses the npm client command line interface, which is installed with Node.js by default.

To check that you have the npm client installed, run npm -v in a terminal/console window.

#### &nbsp;&nbsp;_b. Angular CLI_

we use the Angular CLI to create projects, generate application and library code, and perform a variety of ongoing development tasks etc.

To install the Angular CLI using npm, open a terminal/console window and enter the following command:

     npm install -g @angular/cli

#### Once the initial setup is done :

      Clone from the Git repository.
      Change the working directory to the respective UI folder.
      Run the following command to install the dependant libraries/packages .
         npm i or npm install
      Start Angular app by using the ng serve command.

#### For example,
     
     1. Clone the git repository to your local by running the command in your terminal/console.

           git clone https://github.com/mosip/mosip-ref-impl.git

     2. Change to the respective UI directory by entering the command in terminal/console.

         ex. cd pre-registration-ui.

     3. Once your into the your UI directory folder run the command .
      
         npm i or npm install
    
     4. After installing the packages , you are ready to start the app , to start run the command .

         ng serve
      
     Once the below message is shown in the console/terminal you have successfully started the application .   


    ** Angular Live Development Server is listening on localhost:4200, open your browser on http://localhost:4200/ **
     
### 4. JavaFX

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

_**NOTE:**_ The above section covers the high level topics. Let's say, you have to start Pre-Registrtion web service 'abc'. All the dependent services for 'abc' also should have started, in order for 'abc' service to work.