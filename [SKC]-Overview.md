The Senetas Key Orchestrator (SKC) is a stand alone key orchestration solution designed to support SureDrop in multiple Key Management Solutions (KMS).

While SKC is designed to support SureDrop, it can also be used as a stand alone solution for encryption/decryption of arbitrarily large data using a standardized and modern REST API by abstracting and standardizing multiple back end Key Management Solutions.

Current SKC supports the following back ends:
1. Amazon KMS
2. Senetas Key Vault (with support of IDQ Quantis Quantum Random Number Generator) 
3. Thales SafeNet Luna HSM
4. Thales KeySecure (Classic)
5. SKC can also support itself as a backend KMS as well.


Senetas Key Orchestrator (SKC) should be used in the following situations:

1. When Suredrop needs to connect to multiple KMS's with failover and redundancy
2. When Suredrop needs to connect to a KMS in a geographically different region
3. Where there is high network latency between SureDrop and the KMS.
4. Where KMS availablility may not be 100%
5. Where KMS performamce is an issue
6. Where SureDrop needs to connect to KMS's from different vendors at the same time.
