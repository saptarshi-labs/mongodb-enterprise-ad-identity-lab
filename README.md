# MongoDB Enterprise AD Identity Lab

Hands-on lab on Azure that takes a three-node MongoDB Enterprise replica set from local SCRAM authentication to authentication and authorization managed by Active Directory (LDAP and Kerberos), with TLS, Azure Key Vault secrets, auditing and access reviews. The lab finishes with a rolling upgrade from MongoDB 7.0 to 8.0, proving the external identity setup works the same before and after.

## Status

Work in progress. Planning complete; infrastructure provisioning (Phase 1) next.

## Stack

- MongoDB Enterprise 7.0, upgraded to 8.0
- Red Hat Enterprise Linux 9
- Windows Server (Active Directory, DNS, Kerberos, Certificate Services)
- Microsoft Azure, provisioned with Terraform

## Documentation

- Phase plan: docs/MongoDB_Enterprise_AD_Identity_Lab_Phase_Plan.docx