## Prerequisite: This page assumes that you have a Cosmos DB up and running in Azure. If you do not have one yet follow [the steps to create one](Create-Cosmos-DB-in-Azure) first. It also assumes that you have an Azure Function App ([page how to create Function App in Azure](Azure-Function-create-in-Azure)) running in the cloud and the shopping list Azure Function deployed to it using GitHub Actions ([page how to use the GitHub Action for Azure Functions](Azure-Functions-Continous-Delivery)).

The Azure Functions use Cosmos DB to persist the items in shopping lists. Now, that you have the Azure Functions and a Cosmos DB running in the cloud it is time to connect both. Otherwise, how is the Azure Function supposed to know where to find the Cosmos DB? Yes, you might have already configured the connection from the [Azure Functions to the Cosmos DB locally](Azure-Functions-Cosmos-DB-configuration-locally). However, remember that you never want to check in connection strings to GitHub so from your local setup to deployment the connection information is lost. It needs to be configured in the cloud again.


# Get the Connection String in Azure
1. Open the [Azure Portal](https://portal.azure.com/).
2. Navigate to the resource group you use for this workshop and open the `Azure Cosmos DB account` in it. [[/images/CosmosDB/AzureResourceGroupCosmosDBHighlighted.jpg|Screenshot of Azure Portal with resouce group for this workshop open and red arrow pointing to 'Azure Cosmos DB account' resource]]
3. Open the 'Quick start' page, navigate to the 'Node.js' tab and copy the `PRIMARY CONNECTION STRING` to your clipboard. [[/images/CosmosDB/AzureCosmosDBConnectionString.jpg|Screenshot of Azure Portal with 'Quick start' page of a Cosmos DB resource open and red circle around copy to clipboard button for 'PRIMARY CONNECTION STRING'.]]

# Set Connection String in Function App in Azure
1. Open the [Azure Portal](https://portal.azure.com/).
2. Navigate to the resource group you use for this workshop and open the resource of type `Function App` in it. 
3. In the navigation on the left side go to `Configuration` below 'Settings'. [[/images/Function/AzureFunctionAppConfiguration.jpg|Screenshot of Azure Portal with Function App open and red arrow pointing to 'Configuration' in left side navigation.]]
4. Click '+ New Application setting' under 'Application settings' section to create a new environment variable that will be available to the Functions running in Azure. [[/images/Function/AzureFunctionAppNewAppSettingButton.jpg|Screenshot of Azure Portal with Configuration page of Function App open and red circle around '+ New application setting' button in 'Application settings' section.]]
3. In the 'Add/Edit application setting' prompt you will define the environment variable the Azure Functions can use to connect to the Cosmos DB. 
      * As 'Name' type in `SHOPPING_LIST_COSMOSDB`, which is how the connection string is accessed in the code for the Azure Functions (`process.env.SHOPPING_LIST_COSMOSDB`).
      * For the value paste the Cosmos DB connection string you retrieved in the [Get the Connection String in Azure](#-Get-the-Connection-String-in-Azure) paragraph.
      * Click the 'OK' button to add the application setting.
[[/images/Function/AzureFunctionAppAddEditAppSetting.jpg|Screenshot of Azure Portal with Function App 'Add/Edit application setting' open, 'Name' and 'Value' text fields filled out and red circle around 'OK' button.]]
4. Now that the added application setting shows up in the list you should not forget to click 'Save'. When prompted that the Function App will restart click 'continue'. This will make the new application setting available to your Function App. [[/images/Function/AzureFunctionAppConfigurationSave.jpg|Screenshot of Azure Portal with Function App 'Configuration' page open and red circle around 'Save' button.]]

At this point your Azure Functions running in the cloud have the environment variable with the Cosmos DB connection string available. The shopping list API is now fully functional.