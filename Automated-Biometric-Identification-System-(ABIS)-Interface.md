Providing unique identity for an individual is one of key features of any identity platform.  To achieve this, MOSIP interfaces with Automated Biometric Identification System (ABIS) to de-duplicate an individual's biometric data. MOSIP is designed to integrate with multiple ABISs to leverage expertise of different ABIS providers.  Note that ABIS is used for deduplication during registration, but not for authentication.

## Overview
![](_images/arch_diagrams/ABIS_middleware.png)

## MOSIP-ABIS interface
MOSIP interacts with ABIS only via message queues.  JSON format is used for all control messages.  Biometrics data is exchanged as per [**MOSIP Biometric Data Specifications**](MOSIP-Biometric-Data-Specifications) 

ABIS must support the following types of biometric images
* Unsegmented fingerprint images (4-4-2), (4-1-4-1) and (2-2-2-2-2).
* Individual fingerprint images (segmented)
* IRIS images (left, right)
* Face photograph

ABIS must support the following requests

Management | Registration
-----------|-------------
Ping   | Insert
GetPendingRequests      | Identify
GetReferenceCounts      | Delete
Configure| Ping

ABIS must support [**ABIS APIs**](ABIS-APIs)

## MOSIP ABIS Middleware
A country may use one or more ABIS's to de-duplicate biometric data. The reason for using multiple ABIS's could be
- Use one ABIS for fingerprint and another for Iris
- Use multiple ABIS's for the same biometric data and evaluate the best ABIS based on the de-duplication (However, MOSIP ABIS middleware will not have any logic to evaluate the best ABIS)

MOSIP ABIS middleware will have the following components
- MOSIP ABIS request handler 
- Request router (based on routing policy, an ABIS request is routed to the correct ABIS system)
- ABIS response handler

![MOSIP ABIS Middleware](_images/arch_diagrams/MOSIP_ABIS_middleware.png)
