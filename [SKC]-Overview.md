# Introduction

The Senetas Key Orchestrator (SKC) is a stand alone key orchestration solution designed to support SureDrop in multiple Key Management Solutions (KMS).

While SKC is designed to support SureDrop, it can also be used as a stand alone solution for encryption/decryption of arbitrarily large data using a standardized and modern REST API by abstracting and standardizing multiple back end Key Management Solutions.

Current SKC supports the following back ends:
1. Amazon KMS
2. Senetas Key Vault (with support of IDQ Quantis Quantum Random Number Generator) 
3. Thales SafeNet Luna HSM (Windows version only)
4. Thales KeySecure (Classic)
5. SKC can also support itself as a backend KMS as well.


Senetas Key Orchestrator (SKC) should be used in the following situations:

1. When Suredrop needs to connect to multiple KMS's with failover and redundancy
2. When Suredrop needs to connect to a KMS in a geographically different region
3. Where there is high network latency between SureDrop and the KMS.
4. Where KMS availablility may not be 100%
5. Where KMS performamce is an issue
6. Where SureDrop needs to connect to KMS's from different vendors at the same time.

# OS Support

SKC is written in dotnetcore version 3.1 and supports the following platforms:
1. Windows
2. MacOS
3. Unix

Each platform has differences as follows:

1. Windows  
Windows version supports SKC running as a windows service.  
Windows version supports the Windows Event Log.  

2. Unix  
The Unix version does not support Luna HSM.  

3. MacOS
The MacOS version does not support Luna HSM.

# Overview

The Senetas Key Orchestrator operates as follows:

Back end `Providers` are configured in SKC as Master Encryption Key (MEK) providers.

There may be multiple back end providers configured at any time.

All providers are used for the `encrypt` action, but only one provider is required for the `decrypt` action.

The role of the provider is to take a Data Encryption Key (DEK) and to encrypt/decrypt it on behalf of the SKC.

Providers are configured with a priority similar to mail servers. Providers will be tried in order of lowest network latency within the same priority group during a decrypt action. Once all providers have been exhausted within a priority group and a successful MEK solution has not been determined to decrypt the DEK, the next level of priority will be searched.


