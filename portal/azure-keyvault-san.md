---
title: Azure Key Vault SAN
description: Use the RCL SSL portal to create Multi-Domain SAN SSL/TLS certificates using an Azure DNS Zone and automatically install it in Azure Key Vault
parent: Portal
nav_order: 9
---

# SAN Certificate - Azure Key Vault
**V8.0**

RCL SSL creates TLS/SSL certificates using an [Azure DNS Zone](https://docs.microsoft.com/en-us/azure/dns/dns-zones-records) and automatically saves them to [Azure Key Vault](https://docs.microsoft.com/en-us/azure/key-vault/general/basic-concepts).

A Subject Alternative Name (SAN) TLS/SSL certificate will contain multiple domains in a single certificate. SAN certificates created with an **Azure DNS Zone** will contain the domain (e.g. contoso.com) and the wild card domain (e.g. *.contoso.com) in a single TLS/SSL certificate.

# Single Domains

SAN certificates only allow a single domain. For instance, the two domains 'fabricam.com' and 'contoso.com' are not allowed in a SAN multi-domain certificate.

# Access Control

## Organization Accounts

{: .warning }
Personal Microsoft Accounts (MSA) are not supported for Azure resources in a subscription. Only Microsoft Entra ID (formerly AAD) organizational accounts (also known as ‘Work or School Accounts’) are supported.

If you try to manage an Azure DNS / Key Vault with a MSA account you will get the following error.

![image](../images/portal/arm-consent-error.PNG)

If you signed up for the RCL SSL Portal with a personal Microsoft account (MSA), please follow the instructions in the following link to associate an organization account to your RCL SSL subscription:

- [Sign-In Accounts for RCL SSL Portal](../authorization/sign-in-accounts)

{: .warning }
When signing in with a Work or School account, Multi Factor Authentication (MFA) must be used. If MFA is not used, you will get a MFA error when you try to create a certificate.

## Set Access Control

To create certificates for Azure DNS / Key Vault, the Azure organizational account that you use to login to RCL SSL Portal must either be :

- Have a role of ‘Owner’ or ‘Contributor’ to the subscription containing the Azure DNS Zone(s) / Key Vault(s)

If either of these requirements are not met, the ‘Subscriptions’, 'Key Vault' and ‘DNS Zone’ lists will be empty when you try to create a certificate.

![image](../images/portal/access-control-subscriptions_dns_empty.png)

You may also experience an error message.

![image](../images/portal/access-control-errormsg.png)

To set up access control for your organization account, follow the instructions in the link below :

- [Set Access Control for the organization user](../authorization/access-control-user)

# Create a SSL/TLS Certificate using DNS-01

RCL SSL uses the DNS-01 challenge type to issue certificates for :

- primary domains (e.g. contoso.net)
- subdomains (e.g. store.contoso.net)
- wild card subdomains (e.g. *.contoso.net)

**The DNS challenge type ONLY works with an Azure DNS Zone.**

# Create a DNS Zone and Configure Name Server

If you bought your domain with a domain registrar, you must set up your Azure DNS Zone to manage the records for your domain.

![image](../images/portal/dns-zone-setup.png)

Follow the instructions in the link below to set up your Azure DNS Zone and delegate the name server (NS) records for your domain :

- [Delegate Azure DNS Zone](https://docs.microsoft.com/bs-latn-ba/azure/dns/dns-delegate-domain-azure-dns)

# Azure Key Vault

If you do not have an Azure Key Vault, follow the steps in this link to create one :

- [Create an Azure Key Vault](https://docs.microsoft.com/en-us/azure/key-vault/general/quick-create-portal)

# Set Access Policy for Key Vault

{: .warning }
If you do not set the access policy for Key Vault, you will experience 'Access Denied' or 'Forbidden' errors when you try to create a certificate.

![image](../images/portal/key-vault-access-error.png)

This access policy is required to import the SSL/TLS certificate in a Key Vault in your Azure account. If you have not yet created an access policy for your certificates, then follow these steps.

- In your Azure Key Vault, click on the ‘Access policies’ link. Then click on ‘Create’.

![image](../images/portal/certificate-keyvault-access-policy-add.png)

- Select all the permissions for the ‘Certificate Management Operations’ (select all). Ensure you include the **purge** permission.

- Select all the permissions for the ‘Secret Management Operations’ (select all). Ensure you include the **purge** permission.

![image](../images/portal/certificate-keyvault-access-policy-add2.png)

- Click the 'Next' button when you are done

- Select a service principal : search for the Azure Active Directory organizational user account that you use to login to the RCL SSL portal

![image](../images/portal/certificate-keyvault-access-policy-sp.png)

- Click the ‘Next’ button

- Click the ‘Create’ button when you are done

![image](../images/portal/certificate-keyvault-access-policy-sp2.png)

- The new access policy will be added

![image](../images/portal/certificate-keyvault-permission.png)

# Create the SSL/TLS Certificate

- In the ‘Certificates’ module of the portal, click on the **Create New SSL/TLS Certificate** link

![image](../images/portal/create-new.PNG)

- Select the ‘Azure Key Vault SAN’ option.

![image](../images/portal/azure-keyvault-san-select.PNG)

- Add the data to create the certificate. The image below illustrates sample data.

- The Hostname is the single Domain (eg: 'contoso.com') you are requesting the certificate for. Only a single domain is allowed. The additional wildcard domain (eg: *.contoso.com) will be automatically added to the certificate.

- In the case above, we are requesting a SAN SSL/TLS certificate for the domain, ‘shopeneur.com’. The wild card domain '*.shopeneur.com' will be automatically included in the certificate.

- Select the Key Vault name.

- The Host Name must be valid for the DNS Zone. For instance, the domain ‘shopeneur.com’ is valid for the DNS Zone ‘shopeneur.com’

![image](../images/portal/azure-keyvault-san-create.PNG)

- Click the **Create Button** when you are done

- You will need to wait up to 10 mins to validate the site and install the certificate. When this is done, the SSL/TLS certificate will be displayed in the certificates list.

![image](../images/portal/certificate-ordered.PNG)

- When this is done, the TLS/SSL certificate will be displayed in the certificates list.

![image](../images/portal/certificate-list.PNG)

- You can now access your certificate in your Azure Key Vault in the Azure portal.

![image](../images/portal/certificate-keyvault-azure.png)

# Manually Renewing TLS/SSL Certificates

SSL/TLS certificates will expire in 90 days. You can manually renew a certificate at any point before the expiry date. Click on the 'Renew' link in the 'Manage' menu in the certificates list to update a certificate.

![image](../images/portal/azure-dns-update.PNG)

# Automatic Certificate Renewal and Installation

You can use the [RCL SSL AutoRenew Function](../autorenew/autorenew) to automatically renew certificates in Azure Key Vault.

Follow the instructions in the link to use the AutoRenew function :

- [RCL SSL AutoRenew Function](../autorenew/autorenew)

# Azure Key Vault with Application Gateway

You can use Azure Key Vault certificates with an Azure Application Gateway.

- [SSL/TLS for Azure Application Gateway](../workloads/appgateway.md)

# Azure Key Vault with Azure Kubernetes Service

You can use Azure Key Vault certificates with Azure Kubernetes Service.

- [SSL/TLS for Azure Kubernetes Service](../workloads/aks.md)

# Rate Limits

**There is a rate limit of 50 SSL/TLS certificates per subscription.**

In addition, Let's Encrypt has instituted rate limits to ensure fair usage by as many people as possible. To find out more about these rate limits please refer to the following link :

- [Let's Encrypt Rate Limits](https://letsencrypt.org/docs/rate-limits/)
