---
title: Azure App Service
description: API for creating a certificate for an Azure App Service
parent: API
nav_order: 8
---

# Azure App Service Certificate
**V10.0**

In this section, you will learn how to create and install a [Certificate in Azure App Service](../portal/azure-appservice.md) (including [SAN](../portal/azure-appservice-san.md)) using the [RCL SSL API](./api.md).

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

## Create a Certificate using the HTTP challenge

Before you use the API, ensure you [Take the necessary Precautions in your App Service](../portal/azure-appservice.md#http-validation-precautions) if you are using the HTTP Challenge type. In addition, you should have already configured your [Custom Domain](../portal/azure-appservice.md#add-a-custom-domain-to-your-app-service) for your App Service.

To create a certificate using RCL SSL API, send a **POST** request to :

```bash
/prod/v4/ssl/certificate/subscription/{your-subscription}/schedule/create
```

Include a [Certificate object](./certificate-object.md) in the body of the request in JSON format. The following example shows the required fields for the object.

```json
{
    "certificateName" : "shopeneur.com",
    "rootDomain" : "shopeneur.com",
    "challengeType" : "http",
    "email" : "rcl@mail.com",
    "password" : "password123",
    "target": "Azure App Service",
    "isSAN": false,
    "azureSubscriptionId": "650085hg4-y6u4-875yh-63hs-hfhg73djgrnd",
    "accessToken": "eyJ0eXAiOiJKV1Q...",
    "azureAppServicePlanName" : "standardAppPlan",
    "azureAppServicePlanResourceGroup" : "webRG",
    "azureAppServiceResourceGroup" : "shopeneurRG",
    "azureAppServiceName": "shopeneur",
    "azureAppServiceSlotName" : ""
}
```

The ``certificateName`` is the domain you are requesting the certificate for eg: contoso.com or store.contoso.com , etc.

Example of a ``rootDomain``: If the ``certificateName`` is 'contoso.com' or 'www.contoso.com' or 'store.contoso.com' or '*.contoso.com', then the ``rootDomain`` for any one of these domains is 'contoso.com'.

The ``challengeType`` must be ``http``.

The ``target`` must be ``Azure App Service``.

The ``azureSubscriptionId`` relates to the subscription containing the Azure App Service.

The ``accessToken`` is obtained as described above.

``azureAppServicePlanName`` is the name of the App Service Plan containing the App Service.

``azureAppServicePlanResourceGroup`` is the Azure Resource Group containing the Azure App Service Plan

``azureAppServiceResourceGroup`` is the Azure Resource Group containing the Azure App Service

``azureAppServiceName`` is the name of the Azure App Service

If the App Service is in a slot, provide the ``azureAppServiceSlotName`` otherwise you can omit this property

For an App Service in a slot , the site name should be set to : sitename/slotname , eg. shopeneur/dev



For an App Service in a slot , the site name should be set to : sitename/slotname , eg. shopeneur/dev 

### Example Request

```bash

POST /prod/v4/ssl/certificate/subscription/subscr-0000/schedule/create HTTP/1.1
Host: rclapi.azure-api.net
Content-Type: application/json
Authorization: Bearer resdfre-t435-dkjh-5re6
Content-Length: 1920

{
    "certificateName" : "shopeneur.com",
    "rootDomain" : "shopeneur.com",
    "challengeType" : "http",
    "email" : "rcl@mail.com",
    "password" : "password123",
    "target": "Azure App Service",
    "isSAN": false,
    "azureSubscriptionId": "650085hg4-y6u4-875yh-63hs-hfhg73djgrnd",
    "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1...",
    "azureAppServicePlanName" : "standardAppPlan",
    "azureAppServicePlanResourceGroup" : "webRG",
    "azureAppServiceResourceGroup" : "shopeneurRG",
    "azureAppServiceName": "shopeneur",
    "azureAppServiceSlotName" : ""
}
```

After you make the post request, a ```200 OK``` response will be returned. 

### Example Response

```bash
200 OK
```

Your certificate will be scheduled for creation at a later time. 

After a few minutes, you can access your new certificate using the [Get Certificate API](get-certificate.md) .
You should check the App Service custom domain section to ensure the certificate was installed in the App Service.

## SAN Certificate

When you create a SAN certificate for an App Service which uses the [DNS challenge](../portal/azure-appservice.md#create-a-ssltls-certificate-using-dns) , you must use your Azure DNS Zone to create the certificate.

You should must configure your [Custom Domain](../portal/azure-appservice.md#add-a-custom-domain-to-your-app-service) for your App Service before hand.

Two custom domains must be configured:

- *.[your-requested-domain]
- [your-requested-domain]

When setting the TXT record for the asuid.* validation, you can ignore the error.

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
    "target": "Azure App Service",
    "isSAN": true,
    "azureSubscriptionId": "650085hg4-y6u4-875yh-63hs-hfhg73djgrnd",
    "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJS...",
    "dnsZoneResourceGroup": "shopeneurRG",
    "azureAppServicePlanName" : "standardAppPlan",
    "azureAppServicePlanResourceGroup" : "webRG",
    "azureAppServiceResourceGroup" : "shopeneurRG",
    "azureAppServiceName": "shopeneur",
    "azureAppServiceSlotName" : ""
}
```

The ``rootDomain`` must be the same as your ``Azure DNS Zone`` name

The ``challengeType`` must be ``dns``

### Example Request SAN

```bash

POST /prod/v3/ssl/certificate/subscription/subscr-0000/schedule/create HTTP/1.1
Host: rclapi.azure-api.net
Content-Type: application/json
Authorization: Bearer resdfre-t435-dkjh-5re6
Content-Length: 1965

{
    "certificateName" : "shopeneur.com",
    "rootDomain" : "shopeneur.com",
    "challengeType" : "dns",
    "email" : "rcl@mail.com",
    "password" : "password123",
    "target": "Azure App Service",
    "isSAN": true,
    "azureSubscriptionId": "650085hg4-y6u4-875yh-63hs-hfhg73djgrnd",
    "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGci....",
    "dnsZoneResourceGroup": "shopeneurRG",
    "azureAppServicePlanName" : "standardAppPlan",
    "azureAppServicePlanResourceGroup" : "webRG",
    "azureAppServiceResourceGroup" : "shopeneurRG",
    "azureAppServiceName": "shopeneur",
    "azureAppServiceSlotName" : ""
}
```

After you make the post request, a ```200 OK``` response will be returned. 

### Example Response

```bash
200 OK
```
Your certificate will be scheduled for creation at a later time. 

After a few minutes, you can access your new certificate using the [Get Certificate API](get-certificate.md) .
You should check the App Service custom domain section to ensure the certificate was installed in the App Service.

## Renew a Certificate about to Expire

To renew a certificate about to expire, send a **POST** request to :

```bash
/prod/v3/ssl/certificate/subscription/{your-subscription}/schedule/renew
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
POST /prod/v3/ssl/certificate/subscription/subscr-0000/schedule/renew HTTP/1.1
Host: rclapi.azure-api.net
Content-Type: application/json
Authorization: Bearer resdfre-t435-dkjh-5re6
Content-Length: 1397

{
    "certificateName" : "shopeneur.com",
    "accessToken": "eyJ0eXAiOiJK..."  
}
```

After you make the post request, a ```200 OK``` response will be returned. 

### Example Response

```bash
200 OK
```
Your certificate will be scheduled for update at a later time. 

After a few minutes, you can access your updated certificate using the [Get Certificate API](get-certificate.md) .
You should check the App Service custom domain section to ensure the certificate was installed in the App Service.

## Error Handling

Errors in the API will be returned as plain text in the body of a response, usually with a ```400 Bad Request```

### Example Response

```bash
Certificate name is not defined.
```