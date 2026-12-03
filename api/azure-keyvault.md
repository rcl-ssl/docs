---
title: Azure Key Vault
description: API for creating a Certificate using an Azure DNS Zone and storing it in Azure Key Vault
parent: API
nav_order: 7
---

# Azure Key Vault + DNS Certificate
**V10.0**

In this section, you will learn how to create a [Certificate using an Azure DNS Zone](../portal/azure-keyvault.md) (including [SAN](../portal/azure-keyvault-san.md)) and store the certificate in Azure Key Vault with the [RCL SSL API](./api.md).

## Prerequisites

Before you can use the API, you must first :

- Obtain an [API Key](./authorization.md)
- Create the [CSR Information](../portal/csr-info.md)

## Authorization

Obtain the [API Key](./authorization.md) in the **Subscription > API Key** page in the RCL SSL Portal.

You must include the API Key in the authorization header of a request as a **Bearer Token**.

## API Endpoint

The endpoint for making API requests is :

- https://rclapi.azure-api.net

## Subscription

To make a request to the API, you must use your subscription. You can obtain the subscription value from the **Subscription > Details** page in the RCL SSL Portal.

![image](../images/api_authorization/subscription.png)

## Getting an Azure Access Token

To access resources in your Azure account (eg. DNS Zone, Subscription, etc) , you must get an Azure Access Token.

Follow the instructions in [Access Token for Azure Integrated Certificates](./authorization.md#access-token-for-azure-integrated-certificates)

Ensure you set the [Access Control](../authorization/access-control-app.md) to add certificates to the Azure Key Vault.

## Create a Certificate

To create a certificate using RCL SSL API, send a **POST** request to :

```bash
/prod/v4/ssl/certificate/subscription/{your-subscription}/schedule/create
```

Include a [Certificate object](./certificate-object.md) in the body of the request in jSON format. The following example shows the required fields for the object.

```json
{
    "certificateName" : "shopeneur.com",
    "rootDomain" : "shopeneur.com",
    "challengeType" : "dns",
    "email" : "rcl@mail.com",
    "password" : "password123",
    "target": "Azure Key Vault + DNS",
    "isSAN": false,
    "azureSubscriptionId": "650085hg4-y6u4-875yh-63..",
    "accessToken": "eyJ0eXAiOi....",
    "accessTokenKeyVault":"eyJ0eXAiOiJ5_XjLDJH48VfF7...",
    "dnsZoneResourceGroup": "shopeneurRG",
    "keyVaultName":"rclkeyvault"
}
```

The ``certificateName`` is the domain you are requesting the certificate for eg: contoso.com or store.contoso.com , etc.

The ``rootDomain`` must be the same as your ``Azure DNS Zone`` name.

Example of a ``rootDomain``: If the ``certificateName`` is 'contoso.com' or 'www.contoso.com' or 'store.contoso.com' or '*.contoso.com', then the ``rootDomain`` for any one of these domains is 'contoso.com'.

The ``challengeType`` must be ``dns``.

The ``target`` must be ``Azure Key Vault + DNS``.

The ``azureSubscriptionId`` relates to the subscription containing the Azure DNS Zone and Azure Key Vault.

The ``accessToken`` is obtained as described above.

The ``accessTokenKeyVault`` is obtained as described above.

The ``dnsZoneResourceGroup`` is the Azure Resource Group Containing the Azure DNS Zone.

The ``keyVaultName`` is the name of the Azure Key Vault to save the certificate.

### Example Request

```bash
POST /prod/v4/ssl/certificate/subscription/subscr-0000/schedule/create HTTP/1.1
Host: rclapi.azure-api.net
Content-Type: application/json
Authorization: Bearer resdfre-t435-dkjh-5re6
Content-Length: 3099

{
    "certificateName" : "shopeneur.com",
    "rootDomain" : "shopeneur.com",
    "challengeType" : "dns",
    "email" : "rcl@mail.com",
    "password" : "password123",
    "target": "Azure Key Vault + DNS",
    "isSAN": false,
    "azureSubscriptionId": "650085hg4-y6u4-875yh-63h...",
    "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOi...",
    "accessTokenKeyVault": "eyJ0eXAiOiJKV1QiLC...",
    "dnsZoneResourceGroup": "shopeneurRG",
    "keyVaultName":"rclkeyvault"
}
```

### SAN Certificate

For [SAN Certificates](../portal/stand-alone-san.md), the ``isSAN`` property must be set to ``true``.

The certificate name must be a single domain, eg. `contoso.com`. It must not include commas or additional domains. The additional `*` wild card domain will be added automatically by the API.

### Example Request SAN Certificate

```bash
POST /prod/v4/ssl/certificate/subscription/subscr-0000/order/create HTTP/1.1
Host: rclapi.azure-api.net
Content-Type: application/json
Authorization: Bearer resdfre-t435-dkjh-5re6
Content-Length: 229

{
    "certificateName" : "shopeneur.com",
    "rootDomain" : "shopeneur.com",
    "challengeType" : "dns",
    "email" : "rcl@mail.com",
    "password" : "password123",
    "target": "Azure Key Vault + DNS",
    "isSAN": true,
    "azureSubscriptionId": "650085hg4-y6u4-875yh-63h...",
    "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOi...",
    "accessTokenKeyVault": "eyJ0eXAiOiJKV1QiLC...",
    "dnsZoneResourceGroup": "shopeneurRG",
    "keyVaultName":"rclkeyvault"
}
```

After you make the post request, a ```200 OK``` response will be returned denoting that the certificate was scheduled for creation. 

### Example Response

```bash
200 OK
```

Your certificate will be scheduled for creation at a later time. 

After a few minutes, you can access your new certificate using the [Get Certificate API](get-certificate.md) . 

Check your Azure Key Vault to ensure your certificate was successfully saved in the certificates section.

## Renew a Certificate about to Expire or has Expired

To renew a certificate about to expire or has expired, send a **POST** request to :

```bash
/prod/v4/ssl/certificate/subscription/{your-subscription}/schedule/renew
```

Include a [Certificate object](./certificate-object.md) in the body of the request in jSON format. The following example shows the required fields for the object.

```json
{
    "certificateName" : "shopeneur.com",
    "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJS..."
}
```

### Sample Request

```bash
POST /prod/v4/ssl/certificate/subscription/subscr-0000/schedule/renew HTTP/1.1
Host: rclapi.azure-api.net
Content-Type: application/json
Authorization: Bearer resdfre-t435-dkjh-5re6
Content-Length: 1397

{
    "certificateName" : "shopeneur.com",
    "accessToken": "eyJ0eXAiOiJK..."  ,
    "accessTokenKeyVault": "eyJseerSLC...",
}
```

### SAN Certificate

For [SAN Certificates](../portal/stand-alone-san.md), the certificate name must be the full certificate name. For instance:

- SAN DNS : contoso.com,*.contoso.com

### Sample Request SAN Certificate

```bash
POST /prod/v4/ssl/certificate/subscription/subscr-0000/schedule/renew HTTP/1.1
Host: rclapi.azure-api.net
Content-Type: application/json
Authorization: Bearer resdfre-t435-dkjh-5re6
Content-Length: 1397

{
    "certificateName" : "shopeneur.com,*.shopeneur.com",
    "accessToken": "eyJ0eXAiOiJK..." ,
    "accessTokenKeyVault": "eyJseerSLC...",
}
```

After you make the post request, a ```200 OK``` response will be returned. 

### Example Response

```bash
200 OK
```
Your certificate will be scheduled for update at a later time. 

After a few minutes, you can access your updated certificate using the [Get Certificate API](get-certificate.md) .
Check your Azure Key Vault to ensure your certificate was successfully saved in the certificates section.

## Error Handling

Errors in the API will be returned as plain text in the body of a response, usually with a ```400 Bad Request```

### Example Response

```bash
Certificate name is not defined.
```

### Certificate Creation or Renewal Errors

When you schedule a certificate for creation or renewal, during the process errors will not be displayed. You will need to view errors in the [RCL SSL Portal](../portal/portal.md) in the ``Notifications`` section.