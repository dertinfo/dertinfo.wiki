# Welcome to the DertInfo wiki!

It is here that we’re going to document how parts of the system work to communicate with the wider community. Please note that this documentation will grow and need to be maintained. 

For getting started and getting the project running so that you can start to make changes please refer to the individual README.md files. 

# Architecture

DertInfo consists of the following workloads:

* dertinfo-web - this is the primary website and offers most of the management functionality
* dertinfo-app - this is the mobile app that is used to collect scores during the competition and then teams can view the score sheets and published result by it. 
* dertinfo-api - the core of the solution where all the business logic happens and the connections to persistence (database / storage).
* dertinfo-image-resize - ensures that images provided to the solution are processed to a usable size for the web

DertInfo integrates with the following external services:

* Auth0 - Authentication provider where the user accounts are stored. 
* SQL Server - We Use Azure SQL Database for the SQL Server. Locally we use a MS SQL 2022 Container.
* Azure Event Grid - In some cases we use cloud only services we try to mitigate this where possibly by using locally running equivalents.
* Azure App Configuration - We use this for configuration management. (Uses app configuration in local development)
* Azure Key Vault - We use this for secrets management. (Uses user secrets in local development)
* Send Grid - We use this functionality to send emails. (It's disabled in Development)

Please refer to the individual workloads for the integrations. 

![image](https://github.com/user-attachments/assets/bd69f549-5a24-43c9-beab-a7f10bcbf1ed)

When running locally or in codespaces the following ports are used

| Port | Service |
| --- | -------|
| 44000 | The Database |
| 44100 | The API | 
| 44200 | The Website | 
| 44300 | The App |
| 44400 | The Image Resizing function app |
| 10000 | Azurite Blob Endpoint |