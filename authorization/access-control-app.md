---
title: Access Control - App
description: Learn how to set Access Control for a Microsoft Entra ID application for use in RCL applications
parent: Authorization
nav_order: 5
---

## Set Access Control for the Microsoft Entra ID application
**V10.0**

A user will need to provide **Access Control** to an [Application](./aad-application) for the application to manage the user's Azure Services (Key Vault, DNS Zone and App Services) in a Subscription.

- Go to Azure **Subscriptions**, and open the subscription that contains your Azure Key Vault, DNS Zone, App Services, etc.

- In the subscription, click on 'Access control (IAM)' and add a new **role assignment**

![install](../images/authorization_access_control/add_role.PNG)

- On the top of the page, click on the ``Add`` button and then ``Add role assignment``

- In the ``Add role assignment`` page, click on the **Privileged administrator roles** link

- Select the 'Contributor' role and click the 'Next' button

![install](../images/authorization_access_control/add_role2.PNG)

- Assign access to : ``User, groups or service principal`` and click the ``Select members`` link

- Search for the Microsoft Entra ID [Application](../authorization/aad-application) that was registered and select it. (If you did not register an app previously, please follow the instruction in this link : [Registering an Application](../authorization/aad-application))


![install](../images/authorization_access_control/add_role3.PNG)

- Click the ``Review + assign`` button 

![install](../images/authorization_access_control/add_role4.png)

- In the 'Role assignments' tab, you will see the new role assignment you just added

![install](../images/authorization_access_control/add_role5.png)

{: .information }
You must repeat these steps for each Azure Subscription to access Azure Resources.

## Access Control for Key Vault

If SSL/TLS certificates are to be stored in **Azure Key Vault**, you will need to create a role assignment in IAM. 

{: .warning }
They Key Vault must be set up for `RBAC` and not for `Access Policies`. 

{: .information }
This step is not required, if SSL/TLS certificates are not being stored in Key Vault.

- In your Azure Key Vault, click on the ``Access Control (IAM)`` and then click on ``Role assignments``

![image](../images/portal/certificate-keyvault-access-policy-add.png)

- Click the ``Add`` link at the top of the page and click on ``Add role assignment``

- Select ``Key Vault Administrator`` and click the ``Next`` button

![image](../images/portal/certificate-keyvault-access-policy-add2.png)

- Assign access to : ``User, groups or service principal`` and click the ``Select members`` link

- Search for the Microsoft Entra ID [Application](../authorization/aad-application) that was registered and select it. (If you did not register an app previously, please follow the instruction in this link : [Registering an Application](../authorization/aad-application))

![install](../images/authorization_access_control/add_role3.PNG)

- Click the ``Review + assign`` button 

- The newly added role will be displayed

![image](../images/portal/certificate-keyvault-access-policy.png)
