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


