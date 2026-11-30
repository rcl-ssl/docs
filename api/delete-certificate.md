---
title: Delete Certificate
description: API for deleting a certificate
parent: API
nav_order: 7
---

# Delete a Certificate
**V8.0**

In this section, you will learn how to delete a certificate by its name.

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

## DELETE request

Send a **POST** request to :

```bash
/prod/v4/ssl/certificate/subscription/{your-subscription}/schedule/delete
```

Include a [Certificate object](./certificate-object.md) in the body of the request in JSON format. The following example shows the required properties for the object.

```json
{
    "certificateName" : "shopeneur.com",
}
```
#### For Azure App Service Certificates

```json
{
    "certificateName" : "shopeneur.com",
    "accessToken" : "eyjbthe......"
}
```
The [Access Token](./authorization.md#access-token-for-azure-integrated-certificates) is required to access resources in the App Service.

### Example Request

```bash
DELETE /prod/v4/ssl/certificate/subscription/subscr-0000/schedule/delete HTTP/1.1
Host: rclapi.azure-api.net
Authorization: Bearer resdfre-t435-dkjh-5re6

{
    "certificateName" : "shopeneur.com",
}
```

### SAN Certificate

For [SAN Certificates](../portal/stand-alone-san.md), the certificate name must be the full certificate name. For instance:

- SAN HTTP : contoso.com,www.contoso.com
- SAN DNS : contoso.com,*.contoso.com

### Example Request SAN Certificate

```bash
DELETE /prod/v4/ssl/certificate/subscription/subscr-0000/schedule/delete HTTP/1.1
Host: rclapi.azure-api.net
Authorization: Bearer resdfre-t435-dkjh-5re6

{
    "certificateName" : "shopeneur.com,www.shopeneur.com",
}
```

After you make the post request, a ```200 OK``` response will be returned denoting that the certificate is scheduled for deletion. 

### Example Response

```bash
200 OK
```

## Error Handling

Errors in the API will be returned as plain text in the body of a response, usually with a ```400 Bad Request```

### Example Response

```bash
Certificate name is not defined.
```

### Certificate Deletion Errors

When you schedule a certificate for deletion, during the deletion process errors will not be displayed. You will need to view errors in the [RCL SSL Portal](../portal/portal.md) in the ``Notifications`` section.