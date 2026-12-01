---
title: Access Control - AAD User
description: Learn how to set Access Control for an Azure Active Directory Organization User for use in RCL applications
parent: Authorization
nav_order: 3
---

# Set Access Control for the Organization User
**V10.0**

The Microsoft Entra ID organization (`Work or School`) account that you use to login to the [RCL SSL Portal](../portal/portal.md)  must either be :

- An `Owner` or `Administrator` for your Azure subscription
- Have a role of `Owner` or `Contributor` for your Azure subscription

If either of these requirements are not met, you will not be able to use the RCL SSL Portal to manage your Azure resources (App Services, DNS, Key Vault, etc) in the subscription.

You may also experience an error message.

![image](../images/portal/access-control-errormsg.png)

In this article, you will learn how to set access control for your organization account (`organization user`) to your Azure subscription.

You can select or create a new `user account` in your `Microsoft Entra ID` tenant to sign in to the RCL SSL Portal. Refer to the following link for more information :

- [Organization User Account](./aad-account)

# Subscription Owner

You can determine if your organization account is an `Owner` or `Administrator` on the Azure subscription by logging in to the Azure portal with the same organization account that you use to login to to the the RCL SSL Portal.

- In the Azure portal, search for `Subscriptions` and navigate to it

![image](../images/authorization_signin/access-control-subscriptions-search.png)

- Select a subscription that contain your Azure resources

![image](../images/authorization_signin/access-control-subscription-select.png)

- After you select a subscription, click on the `My permissions` link for the subscription

- Here , you can determine if you are an `Owner` on the subscription

![image](../images/authorization_signin/access-control-mypermissions.png)

# Set Owner or Contributor roles

If the organization account that you use to log in to the RCL SSL Portal is not an `Owner` for the Azure subscription, you need to add the account as an `Owner` or `Contributor` to the Azure subscription.

- Click on the the `Access Control (IAM)` link in the `Subscription` section

- In the subscription, click on `Access control (IAM)` and add a new `role assignment`

![install](../images/authorization_access_control/add_role.PNG)

- Click on the `Privileged administrator roles` link

- Select the `Contributor` or `Owner` role and click the `Next` button

![install](../images/authorization_access_control/add_role2.PNG)

- Search for and select the organization user account that you use to login to the RCL SSL Portal

![image](../images/authorization_signin/access-control-create.png)

- You will see the new role assignment in the `Role assignments` tab

![image](../images/authorization_signin/access-control-list.png)

{: .information }
You must do this for each Azure subscription that you want to use in the RCL SSL Portal.

## Access Policies for Key Vault

If SSL/TLS certificates are to be stored in **Azure Key Vault**, you will need to create a role assignment in IAM for the organization user. 

{: .warning }
They Key Vault must be set up for `RBAC` and not for `Access Policies`. 

{: .information }
This step is not required, if SSL/TLS certificates are not being created for Key Vault.

- In your Azure Key Vault, click on the ``Access Control (IAM)`` and then click on ``Role assignments``

![image](../images/portal/certificate-keyvault-access-policy-add.png)

- Click the ``Add`` link at the top of the page and click on ``Add role assignment``

- Select ``Key Vault Administrator`` and click the ``Next`` button

![image](../images/portal/certificate-keyvault-access-policy-add2.png)

- Assign access to : ``User, groups or service principal`` and click the ``Select members`` link

![install](../images/authorization_access_control/add_role3_user.PNG)

- Click the ``Review + assign`` button 

- The newly added user role will be displayed

![image](../images/portal/certificate-keyvault-access-policy.png)











