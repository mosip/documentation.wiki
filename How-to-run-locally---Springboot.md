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

