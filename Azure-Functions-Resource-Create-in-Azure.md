## Prerequisite: You should have a basic understanding of Azure Functions and already implemented the `AddItemFunction`. If not, take a look at [how to implement an Azure Function](Azure-Functions-Implement-Add-Item).

# Create an Azure Function App resource in Azure
To publish an Azure Function, you will need a `Function App` resource in Azure.

1. Open the [Azure portal](https://portal.azure.com/) in your browser.
2. Navigate to the create page for `Function App`. Here is a direct link to [Create Function App](https://portal.azure.com/#create/Microsoft.FunctionApp).
3. Specify the Function App Resource. [[/images/Function/AzureFunctionAppCreate.jpg|Screenshot of Function App resource create a page in Azure with all the information that are required filled out.]]
     1. Select your Azure Subscription.
     2. Select the resource group you created previously with the name 'shopping-list-bot-workshop-rg'. If you do not have a resource group yet, create a new one. In Azure resource, groups are containers to group related resources. So, it is best to create one resource group for all resources used in this workshop. Then you can later manage or delete all resources at once.
     3. Give your Function App a name, for example, `workshop-shopping-list`. You might have to use a different name because this name needs to be globally unique. You could, for example, append your name.
     4. Leave `Code` selected for the 'Publish' option.
     5. In the 'Runtime Stack' dropdown, select `Node.js`.
     6. Leave the 'Version' as the most recent.
     7. Select a Region that suits your needs.
     5. Click 'Review + create'.
6. Once Azure is done validating the information you provided, click 'Create'.
7. Wait until you get a notification in the Azure Portal saying that your resource is deployed. You can then continue with the next steps.

## NEXT: [Configure your Function in Azure](Azure-Functions-Configuration-in-Azure)