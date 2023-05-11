For managing all configurations in a central location, use Azure App Configuration service. This service allows the configuration settings of all of the apps to be stored and managed from one central location. It has native integration with Azure Key-Vault for referring to secrets stored in AKV.

Here're some useful links:
* [Best Practices](https://learn.microsoft.com/en-us/azure/azure-app-configuration/howto-best-practices)
* [Segregating environment specific configs using Labels](https://learn.microsoft.com/en-us/azure/azure-app-configuration/howto-labels-aspnet-core?tabs=core5x)
* [CI/CD](https://learn.microsoft.com/en-us/azure/azure-app-configuration/push-kv-devops-pipeline)
* [App Configuration - Examples](https://github.com/Azure/AppConfiguration/tree/main/examples)
> * Look at Azure Functions examples to see how App Configuration key-values can be accessed from an Azure Function

* [Azure CLI for App Config](https://learn.microsoft.com/en-us/cli/azure/appconfig?view=azure-cli-latest)