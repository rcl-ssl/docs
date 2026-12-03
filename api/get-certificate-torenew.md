---
title: Get Certificate To Renew
description: API to get certificates to renew
parent: API
nav_order: 4
---

# Get Certificates To Renew
**V10.0**

In this section, you will learn how to get a certificates to renew. This API will provide a list of certificates that will expire within the next 30 days.

## Prerequisites

Before you can use the API you must first :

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

## GET request

Send a **GET** request to :

```bash
/prod/v4/ssl/certificate/subscription/{your-subscription}/get/torenew
```

### Example Request

```bash
GET /prod/v4/ssl/certificate/subscription/subscr-0000/get/torenew HTTP/1.1
Host: rclapi.azure-api.net
Authorization: Bearer resdfre-t435-dkjh-5re6

### Example Response

```json
[
    {
        "certificateName": "shopeneur.com",
        "rootDomain": "shopeneur.com",
        "email": "anil.ripla@gmail.com",
        "challengeType": "DNS",
        "orderUri": "https://acme-staging-v02.api.letsencrypt.org/acme/order/372836193/54370637704",
        "issueDate": "2026-11-30T12:30:47.6975421",
        "expiryDate": "2026-12-16T22:47:42.7828393",
        "target": "Stand ALone",
        "renewal": "Manual",
        "id": 564,
        "subscriptionId": 78,
        "password": "pwd1234",
        "azureSubscriptionId": "",
        "dnsZoneResourceGroup": "",
        "keyVaultName": "",
        "keyVaultCertificateName": "",
        "azureAppServiceResourceGroup": "",
        "azureAppServiceName": "",
        "azureAppServicePlanResourceGroup": "",
        "azureAppServicePlanName": "",
        "azureAppServiceSlotName": ""
    }
]
```

## Error Handling

Errors in the API will be returned as plain text in the body of a response, usually with a ```400 Bad Request```

### Example Response

```bash
Certificate name is not defined.
```