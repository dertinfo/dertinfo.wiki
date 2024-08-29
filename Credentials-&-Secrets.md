# Credentials & Secrets

DertInfo uses a number of third party services to support the offering and therefore there are connections to those services from both the operational plane (for example access tokens for the apps) and the management plane (the user that can log into that service and change settings etc.). In most cases the management plane is the dertinfo@gmail.com account & MFA.

In many case instead of secrets we have assigned managed identity to the resources that access others and manage that access through Microsoft Entra.

This document outlines what credentials and secrets that the system uses in order that we can be vigilant that those are not mistakenly added to source code or revealed. 

## Secrets

The following are the secrets used in the application which we will rotate regularly using scripts all  

### DertInfo - API

- Images Storage Account Access Key - To allow the API to write original images to the storage account. 
- SQL Server Username - The user to access the SQL DB
- SQL Server Password - The password for the SQL Server User
- SQL Server ServerName - The name of the SQL Server. (e.g. localhost:44100)
- SQL Server Database Name - The name of the database (e.g. DertInfoDb)
- Send Grid API Key - To allow the sending of emails via [Twilio SendGrid](https://sendgrid.com/)
- Auth 0 Management Client Secret - to allow the API to update user information at [Auth0](https://auth0.com/)


# Rotating Secrets (Staging & Production)

## Database Credentials

To switch out the user for the database then we need to connect to the database using the admin credentials
Proceed to execute the following on the database server to setup the new user. 
Once complete we can update the values in key vault. 

```
# CREATE A NEW USER

## Run against Server (master) as admin (sa)
CREATE LOGIN your_login_name WITH PASSWORD = 'your_password'; 

## Run against database as admin (sa)
CREATE USER your_user_name FOR LOGIN your_login_name;
ALTER ROLE db_datareader ADD MEMBER your_user_name;
ALTER ROLE db_datawriter ADD MEMBER your_user_name;

# CHANGE THE PASSWORD OF EXISTING USER
## Run against Server (master) as admin (sa)
ALTER LOGIN your_login_name WITH PASSWORD = 'new_password';
```
Once you have either created the new user or changed the password update the details in key vault. In the event of compromised credentials ensure that the user that is compromised is deleted if the password is not changed. 

*The API must be restarted to get the new credentials*

## Images Storage Account

In order to change the key that accesses the storage account then we simply need to go to the images account. Rotate the primary key and update the secret in key vault. 

*It is possible that we could take an approach that results in less downtime or restarts of the API but at this time we need a restart of the API to pick up new configuration as we do not have the update mechanism for checking configuration updates enabled. 

*The API must be restarted to get the new credentials*

## Auth0 - Management Client Secret 

Login to Auth0 and proceed to the tenant for the relevant environment. (dev, test, live)
Proceed to "Applications > DertInfo - X Environment - API Client"

![image](https://github.com/user-attachments/assets/848852be-3858-4415-b1a3-c20c337b8dac)

Proceed into this API Client and Proceed all the way to the danger zone at the bottom. 

Select to "Rotate Secret"

![image](https://github.com/user-attachments/assets/02f65d30-a881-4491-81d8-fd25d3e6ff72)

![image](https://github.com/user-attachments/assets/9cded42f-8fec-4d4c-9b6b-9991d87cd088)

Once the secret is rotated scroll back to the top. Copy the secret and enter it into keyvault. 

*The API will need to be restarted to pick up the changes. 

## Send Grid

??? - Attempting to resolve with them as account frozen. (Could be a result of github scanning)
