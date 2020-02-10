### Vert.x:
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

