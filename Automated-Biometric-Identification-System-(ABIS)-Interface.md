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