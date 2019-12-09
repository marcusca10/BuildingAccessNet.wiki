## Preparations
Before starting, make sure to have created a whitelisted **break glass account** which can logon to Building Access application via **password**.

Note: The password of a break glass account should be changed every time the password was used and be stored in a secure place.

## Create Enterprise application
To start the integration of the application with Azure Active Directory (AD), you have to create an Enterprise application and configure it. For this, please follow the steps below:
1. Navigate to **portal.azure.com** and logon.
2. Select **Enterprise applications**.
3. Within Enterprise Applications, select **New application**.
![](images/azuread-sso1.png)
4. Click on **Create your own application**, input a **name**, and select **Integrate any other application you don't find in the gallery**. Click **Create**.
5. You will automatically be redirected to the application's overview page.

## Configure Enterprise application
To make SSO work, several steps have to be taken. 
1. Users & Groups must be assigned.
2. SSO must be configured.
3. Users must be provisioned within the Building Access Net app.
All steps are explained in detail below.

### Assign Users & Groups
Select **Users and Group** in the menu on the left and click **New User**. There, select the user(s)/group(s) you would like to have access to the application. 
![](images/azuread-sso3.png)
After selecting the group, click **Assign** at the bottom of this blade.
![](images/azuread-sso4.png)
### Configure SSO
1. In the menu on the left, select **Single sign-on** and click on **SAML**.
![](images/azuread-sso5.png)
2. Configure the app for single sign-on in the respective menu blade. For this, start with the first box (Basic SAML Configuration) and click on the **icon for edit**.
![](images/azuread-sso6.png)
3. To get the data for configuring single sign-on in Azure AD, open a new browser tab and go to the application’s administration page. 
* **Logon** with the previously set up **break-glass account**.
* Go to the **application administration** page within the application.
* Select **SSO** and click on **Edit**.
![](images/azuread-sso7.png)

Make sure that the configuration data is the same in both, SSO settings in the application as in Azure AD. 

4. In the Basic SAML Configuration tab in Azure AD, enter the following values for:
* Identifier (Entity ID): This must be a unique identifier. For convenience, you can use the **URL of the app** itself.
Enter the Identifier you chose into the **Realm** field of the SSO settings in the application.
* Reply URL (Assertion Consumer Service URL): From the SSO configuration page of the Building Access Net app, copy the **CallbackPath** value into the field for **Reply URL (Assertion Consumer Service URL)** within the SSO configuration page named Basic SAML Configuration in Azure AD.
* Sign on URL: Within the Basic SAML Configuration in Azure AD tab, also enter the **Sign on URL**. You can find the required value in once you **Log Off** from the Building Access Net application and click on **Log In**.
5. Click on **Save**, and close the Basic SAML Configuration tab.
6. In the application's SSO configuration page, enter the following values for:
* MetadataAddress: From the SAML Signing Certificate section in the SSO's configuration page, copy the **App Federation Metadata Url**. Paste the **App Federation Metadata Url** into the field **MetadataAddress** of the application's SSO properties.
![](images/azuread-sso9.png)
* Enter the name of your tenant into the field **Caption** within the application's SSO properties.
7. Click on **Save**. You will be redirected to the **Tenant overview page**, where you can see that SSO is now configured for your tenant.

SSO is now configured.

### User Provisioning
As of November 2019, automatic user provisioning is not yet supported, thus, please perform the following actions to provision a user for the Building Access Net app:
1. **Logon** to the **Building Access Net app** with your **break glass account**.
2. Click on **Users**.
3. Select **New User**. Add a user in the Building Access app which you would like to have access to the application (via SSO).
![](images/azuread-sso10.png)
4. Make sure, that the user you just provisioned within the Building Access app, was added as a user when assigning Users & Groups.

## Testing
To test, if single sign-on is working as expected, perform the following:
1. Open an in-private browser window and type: https://myapplications.microsoft.com
![](images/azuread-sso11.png)
2. Login with the user you provisioned within Users and Groups in Azure AD, as well as in the application. 
3. You should now see the Building Access app in your applications overview.
4. Click on the Building Access app.
5. Enter the email address of the user and see the SSO magic happen. :)