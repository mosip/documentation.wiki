# Approach to Run The Services Locally

### Background

This document is intended for the Open source developers. Before the contribution, the contributor might like to run the service locally. On a high level following technologies are there in MOSIP, please click on the items to refer to the knowledge base of the corresponding technologies you work. 

1. Springboot 
2. Vert.x 
3. Angular 
4. JavaFX

### 1. Springboot:

In order to run any springboot services, you need the following items,

&nbsp;&nbsp;_a. Auth server_

&nbsp;&nbsp;_b. Config server_

&nbsp;&nbsp;_c. Database things necessary for the current service_

&nbsp;&nbsp;_d. Master data is optional. But, having this will help you to have the feel that you are working on some real data._


Let's go through each one of the item and see how to make them up and running before you start your service. Each item have to be run in the sequential order.

#### a. Auth server

Every service is protected. You must pass the Auth token in the request to access the service. But, to run locally, you can disable this for the ease of development.

**Steps to disable the authentication and authorization**

Step i: Clone the commons repository

Step ii: In kernel-auth-adapter,

```
- io.mosip.kernel.auth.adapter.config.SecurityConfig
  set to @EnableGlobalMethodSecurity(prePostEnabled = false)
- io.mosip.kernel.auth.adapter.filter.AuthFilter
  change method definition as below :
  private String[] allowedEndPoints() {
	return new String[] {"**"};
  }
```

Step iii: Do clean install of kernel-auth-adapter

```
mvn clean install
```

#### b. Config server

All the configuration values are retrieved from the config server. Start the local config server through the following steps,

**Steps to start your local config server**

Step i: Clone the mosip-config-mt

Step ii: Update the urls in application-{spring.profiles.active}.properties to make sure it is hitting the locally running services.

Step iii: Download the latest kernel config server jar file. For example,
https://repo.maven.apache.org/maven2/io/mosip/kernel/kernel-config-server/1.0.5/kernel-config-server-1.0.5.jar file to your local directory

Step iv: Run the jar use below command,

```
  java -jar -Dspring.profiles.active=native -Dspring.cloud.config.server.native.search-locations=file:{mosip-config-mt}/config -Dspring.cloud.config.server.accept-empty=true -Dspring.cloud.config.server.git.force-pull=false -Dspring.cloud.config.server.git.cloneOnStart=false -Dspring.cloud.config.server.git.refreshRate=0 {jarName}
```

For example,

```
  java -jar -Dspring.profiles.active=native -Dspring.cloud.config.server.native.search-locations=file:D:\MOSIP\mosip-config-mt\config -Dspring.cloud.config.server.accept-empty=true -Dspring.cloud.config.server.git.force-pull=false -Dspring.cloud.config.server.git.cloneOnStart=false -Dspring.cloud.config.server.git.refreshRate=0 kernel-config-server-1.0.6-SNAPSHOT.jar
```

Step v: To verify the config-server, hit the below url from browser

```
http://localhost:51000/config/*/{spring.profiles.active}/{spring.cloud.config.label}/{spring.cloud.config.name}-{spring.profiles.active}.properties
```

For example,

```
http://localhost:51000/config/*/dev/master/kernel-dev.properties
```

NOTE: All the values will be present in their respective bootstrap.properties

**Database Services**

- Database service such as Audit service is part of all the modules, which needs to be run first as it will have all the audit entries corresponding to the operation performed.
- To run the Audit service

  - Change the following properties in bootstrap.properties in kernel-auditmanager-service

    spring.cloud.config.uri=http://localhost:51000/config

    spring.profiles.active={profile}

  - Change the following properties in application-{profile}.properties in

    audit_database_url=jdbc:h2:mem:mosip_audit (in case of H2 database)

    audit_database_username={username}

    audit_database_password={password}

    mosip.kernel.masterdata.audit-url=http://localhost:8081/v1/auditmanager/audits

  - To enable H2 console and for custom Console URL, add following properties in respective bootstrap.properties

    spring.h2.console.enabled=true

    spring.h2.console.path=/admin/h2-console/

    URL - http://localhost:{server.port}/{spring.h2.console.path}
```
For example - http://localhost:8081/admin/h2-console/
```

  All the values will be present in their respective bootstrap.properties
