### Sandbox deployment
[Single machine installer](https://github.com/mosip/mosip-infra/tree/master/deployment/sandbox) based on MiniKube and Docker is available.  The installer has Ansible scripts to install MOSIP with a single click.

### Production Deployment
* [Architecture diagram](https://github.com/mosip/mosip-infra/blob/master/deployment/production/mosip_deployment_architecture.png)
### Bill Of Material _(WIP)_
  1. Compute machines (VM/Bare Metal):  4 Core, 16GB RAM
  1. DB machines: 4 Core, 32 GB
  1. Storage - SAN/NAS 
  1. HSM (Hardware Security Module)
  1. Load Balancers
  1. Firewalls
  1. Routers/Software Defined Network
  1. IDS/IPS 
  1. Laptops with TPM (for registrations)
  1. Fingerprint slap scanners
  1. Iris scanners
  1. Camera
  1. Document scanners (optional)
  1. Printers (optional)
  
### Customisation for a country
MOSIP allows high configurability to customise and deploy for a country.  Refer [[here|Customisations for a Country]] for details.