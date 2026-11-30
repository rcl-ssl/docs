---
title: API Authorization
description: Adding the Client Id to a subscription
parent: API
nav_order: 2
---

## Authorization
**V10.0**

You will use the Api Key to obtain authorized access to API resources.

## Get the Api Key

- In the [RCL SSL Portal](../portal/portal.md) side menu, click on **Subscription > API Key**

- In the ``API Key`` page, you can view the API Key

![image](../images/api_authorization/api-key.png)

## Access Token for Azure Integrated Certificates

If you create a certificates using any of the following targets :

- Azure DNS
- Azure DNS + Key Vault
- Azure App Service

You must include a Azure access token to access your Azure resources.

## Getting an Azure Access Token

To access resources in your Azure account (eg. DNS Zone, Subscription, etc) , you must get an Azure Access Token.

Register a [Microsoft Entra ID Application ](../authorization/aad-application.md) and obtain the following credentials from the application :

```bash
- Client ID (Application ID)
- Tenant ID (Directory ID)
- Client Secret
```

## Setting Access Control

Set [Access Control](../authorization/access-control-app.md) for your application to access your Azure Subscription that contains
your Azure resources (eg. DNS Zone, etc)

To obtain an access token, send a **POST** request to the Microsoft endpoint :

```bash
https://login.microsoftonline.com/{your-tenantid}/oauth2/token
```

Include your credentials in the body of your request as x-www-form-urlencoded

```bash
client_id={your-client-id}&resource=https://management.core.windows.net&client_secret={your-client-secret}&grant_type=client_credentials
```

### Example Request

```bash
POST /547599-bc546-6574-hgf5-rtb-57ls8548hr/oauth2/token HTTP/1.1
Host: login.microsoftonline.com
Content-Type: application/x-www-form-urlencoded

client_id=gjj5ng9-64yhd-laogr-yt45-bjfhatrn45&resource=https://management.core.windows.net&client_secret=djfFrD~7tyHFDSmf_jdfvepgn_hhdbrgr3uHSvd&grant_type=client_credentials

```

### Example Response

```json
{
    "token_type": "Bearer",
    "expires_in": "3599",
    "ext_expires_in": "3599",
    "expires_on": "1733332372",
    "not_before": "1733328472",
    "resource": "00000002-0000-0000-c000-000000000000",
    "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsIng1dCI6Inp4ZWcyV09OcFRrd041R21lWWN1VGR0QzZKMCIsImtpZCI6Inp4ZWcyV09OcFRrd041R21lWWN1VGR0QzZKMCJ9.eyJhdWQiOiIwMDAwMDAwMi0wMDAwLTAwMDAtYzAwMC0wMDAwMDAwMDAwMDAiLCJpc3MiOiJodHRwczo"
}
```

You can now obtain the access token from the 'access_token' property in the response.

### Access Token for Azure Key Vault

To obtain an access token for Azure Key Vault, send a **POST** request to the Microsoft endpoint :

```bash
https://login.microsoftonline.com/{your-tenantid}/oauth2/token
```

Include your credentials in the body of your request as x-www-form-urlencoded

```bash
client_id={your-client-id}&resource=https://vault.azure.net&client_secret={your-client-secret}&grant_type=client_credentials
```

Use the resource as :

```bash
https://vault.azure.net
```

### Example Request

```bash
POST /547599-bc546-6574-hgf5-rtb-57ls8548hr/oauth2/token HTTP/1.1
Host: login.microsoftonline.com
Content-Type: application/x-www-form-urlencoded

client_id=gjj5ng9-64yhd-laogr-yt45-bjfhatrn45&resource=https://management.core.windows.net&client_secret=djfFrD~7tyHFDSmf_jdfvepgn_hhdbrgr3uHSvd&grant_type=client_credentials

```

### Example Response

```json
{
    "token_type": "Bearer",
    "expires_in": "3599",
    "ext_expires_in": "3599",
    "expires_on": "1733332372",
    "not_before": "1733328472",
    "resource": "00000002-0000-0000-c000-000000000000",
    "access_token": "eyJ0eXAiOiJKV1QiL...."
}
```

You can now obtain the access token for Azure Key Vault from the 'access_token' property in the response.