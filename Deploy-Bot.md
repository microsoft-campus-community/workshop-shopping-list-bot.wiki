## Prerequisite: This page assumes that you have a resource group for this workshop in Azure. If you do not have it open [TODO insert link to very beginning](Bot-Basics) first. It also assumes that you have forked this repository and have the bot working locally. If you do not have a working bot go back to [Test Bot locally](test-bot-locally). You will also need the [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli) on your development machine.

On this page you are going to deploy a working bot to Azure so you can connect it to different messaging channels later.

# Creating Azure resources for the bot
A bot is a web service, so it needs an Azure App Service Plan and an Azure Web App. In addition, you will need an Azure Bot Service which allows you to configure the different messaging channels.
You could create these resources by hand. However, every bot created with the Yeoman generator includes Azure Resource Manager (ARM) templates. They define all the resources needed. You find them in the `shopping-list-bot/deploymentTemplates` folder.
1. Open the Azure CLI and login with `az login`. 
2. Type in the following command `az deployment group create --resource-group "shopping-list-bot-workshop-rg" --template-file "<path-to-template-with-preexisting-rg.json>" --parameters appId="<app-id-from-previous-step>" appSecret="<password-from-previous-step>" botId="<id or bot-app-service-name>" newWebAppName="<bot-app-service-name>" newAppServicePlanName="<name-of-app-service-plan>" appServicePlanLocation="<region-location-name>" --name "<bot-app-service-name>"`
  * Replace `shopping-list-bot-workshop-rg` with the name of you resource group.
