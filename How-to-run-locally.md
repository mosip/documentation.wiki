# Approach to Run The Services Locally

**Background**

- Running the services locally to add or modify the features.

The target users are-

- Open Source Developers

The key requirements-

- Anyone should be able to run the code in their local.

**Steps**

**Disable Authentication And Authorization:**

- Clone the commons repository
- In kernel-auth-adapter
- io.mosip.kernel.auth.adapter.config.SecurityConfig
  set to @EnableGlobalMethodSecurity(prePostEnabled = false)
- io.mosip.kernel.auth.adapter.filter.AuthFilter
  change method defination as below :
  private String[] allowedEndPoints() {
  return new String[] {"\*\*"};
  }
- Do clean install of kernel-auth-adapter (mvn clean install)

**Running the Config Server locally**

- Clone the mosip-config-mt.
- Update the urls in application-{spring.profiles.active}.properties to make sure it is hitting the locally running services.
- Navigate to the path :
  {localPath}/commons/kernel/kernel-config-server/target/
- To run the jar use below command
  java -jar -Dspring.profiles.active=native -Dspring.cloud.config.server.native.search-locations={mosip-config-mt}/config -Dspring.cloud.config.server.accept-empty=true -Dspring.cloud.config.server.git.force-pull=false -Dspring.cloud.config.server.git.cloneOnStart=false -Dspring.cloud.config.server.git.refreshRate=0 {jarName}
- To verify the config-server, hit the below url from browser
  http://localhost:51000/config/*/{spring.profiles.active}/{spring.cloud.config.label}/{spring.cloud.config.name}-{spring.profiles.active}.properties

  All the values will be present in their respective bootstrap.properties

**Mandatory Services**

- Audit service is part of all the modules, it needs to be run first before running any other services.
- To run the Audit service

  - Change the following properties in bootstrap.properties in kernel-auditmanager-service
    - spring.cloud.config.uri=http://localhost:51000/config
    - spring.profiles.active={profile}
  - Change the following properties in application-{profile}.properties in
    audit_database_url=jdbc:h2:mem:mosip_audit (in case of H2 database)
    audit_database_username={username}
    audit_database_password={password}
    mosip.kernel.masterdata.audit-url=http://localhost:8081/v1/auditmanager/audits

  - To enable H2 console and for custom Console URL, do following changes in 
    - Add the following properties in respective bootstrap.properties
      - spring.h2.console.enabled=true
      - spring.h2.console.path=/admin/h2-console/
    - Add following code in package io.mosip.kernel.auth.adapter.config.SecurityConfig in the method configure(HttpSecurity http) 
       http.headers().frameOptions().disable();
    - URL - http://localhost:{server.port}/{spring.h2.console.path}

  All the values will be present in their respective bootstrap.properties
