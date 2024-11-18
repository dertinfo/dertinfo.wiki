There are a number of standard ways that we protect the application. These are:

# CORS Origins

We restrict access to the API to only the origins of the Web and App clients. Using the applied policy at the API "AllowSpecificOrigins" policy

This policy takes the url values from the appsettings.json file and applies those values as the origin. By default these are:

```
"Cors": {
    "AllowedOrigins": "http://localhost:44200,http://localhost:44300"
  },
```

The staging and production settings are defined in AzureAppConfigurion which replaces these settings at runtime in the targeted environment. 