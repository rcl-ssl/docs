---
title: Get Certificate
description: API to get a certificate by its name
parent: API
nav_order: 3
---

# Get a Certificate
**V10.0**

In this section, you will learn how to get a certificate by its name.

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
/prod/v4/ssl/certificate/subscription/{your-subscription}/get/certificatename/{your-certificate-name}
```

### Example Request

```bash
GET /prod/v4/ssl/certificate/subscription/subscr-0000/get/certificatename/shopeneur.com HTTP/1.1
Host: rclapi.azure-api.net
Authorization: Bearer resdfre-t435-dkjh-5re6
```

### Example Response

```json
{
    "certificateName": "shopeneur.com",
    "rootDomain": "shopeneur.com",
    "email": "rcl@mail.com",
    "challengeType": "http",
    "orderUri": "https://acme-staging-v02.api.letsencrypt.org/acme/order/372836193/54357068164",
    "issueDate": "2026-11-24T06:44:46.3956939",
    "expiryDate": "2027-02-22T06:44:46.3958253",
    "target": "Stand ALone",
    "renewal": "Manual",
    "id": 548,
    "subscriptionId": 78,
    "password": "password123",
    "pfxString": "MIACAQMwgAYJK.......",
    "certificateDownloadUrl": {
        "pemUrl": "https://rclstr......",
        "pfxUrl": "https://rclstr......",
        "cerUrl": "https://rclstr......",
        "crtUrl": "https://rclstr......",
        "txtUrl": "https://rclstr......",
        "keyUrl": "https://rclstr......",
        "keyTxtUrl": "https://rclstr......",
        "certCrtUrl": "https://rclstr......",
        "cabundleCrtUrl": "https://rclstr......",
        "fullchainCrtUrl": "https://rclstr......"
    }
}
```

### SAN Certificates

For For [SAN Certificates](../portal/stand-alone-san.md), you must include the full certificate name and not just the single domain in the ``GET`` request. For instance:

- HTTP SAN Certificate: shopeneur.com,www.shopeneur.com
- DNS SAN Certificate: shopeneur.com,*.shopeneur.com

## Error Handling

Errors in the API will be returned as plain text in the body of a response, usually with a ```400 Bad Request```

### Example Response

```bash
Certificate name is not defined.
```


