### _Major Task, IV.5_
_Implement WAF/ModSecurity (hardened) + HashiCorp Vault for secrets:_
* _Configure strict ModSecurity/WAF_
* _Manage secrets in Vault (API keys, credentials, environment variables), encrypted and isolated_

***

### Part 2 of 2

# Vault

## 1. Description
[Vault](https://developer.hashicorp.com/vault/docs) provides centralized, well-audited privileged access and secret management for mission-critical data whether you deploy systems on-premises, in the cloud, or in a hybrid environment.

* [Manage static secrets](https://developer.hashicorp.com/vault/docs/about-vault/why-use-vault/static-secrets)
* [Manage certificates](https://developer.hashicorp.com/vault/docs/about-vault/why-use-vault/certificates)
* [Manage identities and authentication](https://developer.hashicorp.com/vault/docs/about-vault/why-use-vault/identities)
* [Manage 3rd-party secrets](https://developer.hashicorp.com/vault/docs/about-vault/why-use-vault/3rd-party-secrets)
* [Manage sensitive data](https://developer.hashicorp.com/vault/docs/about-vault/why-use-vault/sensitive-data)
* [Support regulatory compliance](https://developer.hashicorp.com/vault/docs/about-vault/why-use-vault/regulatory-compliance)

## Secrets engines for static and dynamic secrets
"1. Secrets engines manage and return two types of secrets - static and dynamic secrets.  
Examples of static secrets include 3rd party tokens, API keys, application keys, PKI certificates, PGP keys, encryption keys, usernames, and passwords. The KV secrets engine stores and manages static secrets.  
2. Dynamic secrets usually integrate with a 3rd party platform that receives requests from Vault to generate the credentials.  
Examples of dynamic secrets include database keys, cloud provider credentials, any short lived secrets."
![static and dynamic secrets](https://developer.hashicorp.com/_next/image?url=https%3A%2F%2Fcontent.hashicorp.com%2Fapi%2Fassets%3Fproduct%3Dtutorials%26version%3Dmain%26asset%3Dpublic%252Fimg%252Fvault%252Fdiagram-wiv-secrets-engines-dark.png%26width%3D960%26height%3D540%23dark-theme-only&w=1920&q=75&dpl=dpl_HgHUkHC8LskVHkTNGPZdeGmgLovz)

## Data encryption
"To handle encryption of data at rest, the team can use the versioned key/value (kv) secrets engine. Data is stored as key/value pairs and encrypted within the configured physical storage for Vault."
![Data encryption](https://developer.hashicorp.com/_next/image?url=https%3A%2F%2Fcontent.hashicorp.com%2Fapi%2Fassets%3Fproduct%3Dtutorials%26version%3Dmain%26asset%3Dpublic%252Fimg%252Fvault%252Fdiagram-wiv-data-encryption-features-dark.png%26width%3D960%26height%3D540%23dark-theme-only&w=1920&q=75&dpl=dpl_HgHUkHC8LskVHkTNGPZdeGmgLovz)

##  Access control
"Vault provides a rich collection of access control capabilities, including access control list policies (ACL policies), control groups, and Sentinel policies."
![Access control](https://developer.hashicorp.com/_next/image?url=https%3A%2F%2Fcontent.hashicorp.com%2Fapi%2Fassets%3Fproduct%3Dtutorials%26version%3Dmain%26asset%3Dpublic%252Fimg%252Fvault%252Fdiagram-wiv-access-control-features-dark.png%26width%3D960%26height%3D540%23dark-theme-only&w=1920&q=75&dpl=dpl_HgHUkHC8LskVHkTNGPZdeGmgLovz)