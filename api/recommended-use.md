---
title: Recommended Use
description: Recommendations for use of the API
parent: API
nav_order: 12
---

# Recommended Use
**V10.0**

In this section, you will get recommendations of how to use the RCL SSL API. 

# Purpose of the APIs

The main purpose of the APIs is to develop a workflow to **automatically renew certificates created in the Azure Portal that are about to expire.**

# Azure Integrated Certificates

It its recommended to use the [RCL SSL Auto Renew Function](../autorenew/autorenew.md) to automatically renew certificates created with the following options:

- [Azure Key Vault + DNS](../portal/azure-keyvault.md) (including [SAN](../portal/azure-keyvault-san.md))
- [Azure DNS](../portal/azure-dns.md) (including [SAN](../portal/azure-dns-san.md))
- [Azure App Services](../portal/azure-appservice.md) (including [SAN](../portal/azure-appservice-san.md)) 


# General Steps on creating an automatic renewal workflow

## Search for certificates about to expire

- On a weekly basis, you can make a request to [Get Certificates To Renew](../api/get-certificate-torenew.md)

- Alternatively, you can [Get Specific Certificates](../api/get-certificate.md) check its expiry date and determine if it is about to expire

- Calling this API more than once a week will be flagged as an `Abuse of the API`

## Schedule certificates for renewal

- Once you get the certificates to renew from the API above, you can schedule each certificate for renewal

- Use the following APIs to renew certificates created with these options :

    - [Azure DNS](./azure-dns.md#renew-a-certificate-about-to-expire-or-has-expired)
    - [Azure DNS + Key Vault](./azure-keyvault.md#renew-a-certificate-about-to-expire-or-has-expired)
    - [Azure App Service](./azure-appservice.md#renew-a-certificate-about-to-expire)

- Attempting to renew a certificate that is not about to expire will be flagged as an `Abuse of the API`

## Ensure certificates has been renewed

- You will need to wait for some time after a certificate has been scheduled for renewal, then use the [Get Certificate](./get-certificate.md) to verify that is has been renewed

## API Fair Use

To prevent abuse of the API, comply with the following

- Do not make excessive calls to the API. One call ever week to get certificates to renew and subsequently up to 10 calls to renew and check the certificates is acceptable

- Ensure your API calls do not fail by attempting to create new certificate orders for certificates that already exist, or trying to renew certificates that are not about to expire

- Do not excessively create new certificates and delete other certificates to abuse the 50-certificate threshold limit for a subscription

{: .warning }
If in our sole opinion that there is any `Abuse of the API`, your access to the API  will be throttled or suspended





