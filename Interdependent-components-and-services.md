## ID Repository

The dependent services for ID Repository are mentioned below:

* id-repository-identity-service

     *  Kernel-auditmanager-service in Kernel module.
     *  Kernel-auth-service in Kernel module. 
	 *  Kernel-config-server  in Kernel module. 
	 *  Kernel-cryptomanager-service in Kernel module. 
	 *  Kernel-masterdata-service in Kernel module. 
	 
* id-repository-vid-service
	 
	 *  Kernel-auditmanager-service in Kernel module. 
	 *  Kernel-auth-service in Kernel module. 
	 *  Kernel-config-server in Kernel module. 
	 *  Kernel-cryptomanager-service in Kernel module. 
	 *  Kernel-masterdata-service in Kernel module. 
	 *  Kernel-vidgenerator-service in Kernel module. 
	 *  id-repository-identity-service in ID Repository module. 
	 
	 
## ID Authentication

The dependent services for ID Authentication are mentioned below:

* authentication-internal-service
	 
	 *  Kernel-auditmanager-service in Kernel module.  
	 *  id-repository-identity-service in ID Repository module.  
	 *  id-repository-vid-service in ID Repository module.  
	 *  Kernel-otpmanager-service in Kernel module.  
	 *  Kernel-cryptomanager-service in Kernel module.  
	 *  Kernel-masterdata-service in Kernel module.  
	 *  Kernel-auth-service in Kernel module.  
	 *  Kernel-signature-service in Kernel module.  

* authentication-otp-service
	 
	 *  Kernel-auditmanager-service in Kernel module.  
	 *  Kernel-auth-service in Kernel module.  
	 *  id-repository-identity-service in ID Repository module.  
	 *  id-repository-vid-service in ID Repository module.  
	 *  Kernel-cryptomanager-service in Kernel module.  
	 *  kernel-otpmanager-service in Kernel module.  
	 *  kernel-signature-service in Kernel module.  

* authentication-kyc-service
	 
	 *  Kernel-auditmanager-service in Kernel module.  
	 *  id-repository-identity-service in ID Repository module.  
	 *  id-repository-vid-service in ID Repository module.  
	 *  Kernel-otpmanager-service in Kernel module.  
	 *  Kernel-cryptomanager-service in Kernel module.  
	 *  kernel-tokenidgenerator-service in Kernel module.  
	 *  kernel-signature-service in Kernel module.  
	 *  kernel-masterdata-service in Kernel module.  
	 
* authentication-service
	 
	 *  Kernel-auditmanager-service in Kernel module.  
	 *  id-repository-identity-service in ID Repository module.  
	 *  id-repository-vid-service in ID Repository module.  
	 *  Kernel-otpmanager-service in Kernel module.  
	 *  kernel-smsnotification-service in Kernel module.  
	 *  kernel-emailnotification-service in Kernel module.  
	 *  kernel-cryptomanager-service in Kernel module.  
	 *  kernel-tokenidgenerator-service in Kernel module.  
	 *  kernel-masterdata-service in Kernel module. 
	 *  kernel-signature-service in Kernel module.
	 
	 
## Registration Processor

The dependent services for the Registration Processor vert.x stages are mentioned below:

* registration-processor-packet-receiver-stage

     *  cryptomanager/decrypt in Kernel module.
     *  auditmanager/audits in Kernel module. 

* registration-processor-packet-uploader-stage

     *  cryptomanager/decrypt in Kernel.
     *  auditmanager/audits in Kernel.

* registration-processor-packet-validator-stage

     *  maserdata in Kernel module
     *  idrepository module all services.
     *  auditmanager/audits in Kernel module
     *  preregistration/v1/sync/consumedPreRegIds in pre-registration module

* registration-processor-osi-validator-stage

     *  maserdata in Kernel module
     *  idrepository module all services.
     *  auditmanager/audits in Kernel module
* registration-processor-manual-verification-stage
    *  maserdata in Kernel module
    * signature/sign in Kernel module
* registration-processor-biometric-authentication-stage
     *  idrepository module all services.
     *  auditmanager/audits in Kernel module
* registration-processor-uin-generator-stage
     * uingenerator/uin   in Kernel module
     *  idrepository module all services.
     *  auditmanager/audits in Kernel module
* registration-processor-printing-stage
     *  idrepository module all services.
     *  auditmanager/audits in Kernel module
* registration-processor-demo-dedupe-stage
     *  idrepository module all services.
     *  auditmanager/audits in Kernel module
