## Prerequisite: This page assumes that you have an Azure Function resource up and running in the cloud. If you do not have one running you should [create a Function in Azure](create-function-in-azure). In addition, you will need a fork of this repository.

In this page you will learn how to get the Function project you have locally up and running in the cloud. There are separate ways how to deploy an Azure Function. This workshop includes a GitHub Actions continuous deployment pipeline. 

While continuous deployment pipelines can be difficult to understand or get right in the beginning, because they are not as transparent to run or debug than code is. Often multiple servers and organizations are involved so it can be hard to line up all of them.
However, once a continuous deployment pipeline is working it is extremely rewarding. You will be able to deploy every time you push a change without having to move your mouse an inch. It is also easier to reproduce for other team members or in this case workshop participants. Also let's be real, continuous deployment is a big deal in real world software development. So why should a workshop not teach you the complete picture.

GitHub has a marketplace for Actions you can run inside your own pipeline. This means that building a pipeline consists of finding fitting existing Actions in combination with writing some command line scripts.
Let's dive into it.

# The Action
In the root of the repository, you can find the .github/workflows folder where all GitHub actions continuous delivery pipelines for this workshop are defined.
The GitHub Action for deploying the Azure Function to the cloud is defined in `main_shopping-list-functions.yml` file.

Let's go over how this Action is defined.

The `on` part of the yml file tells GitHub when to run this action.
```
on:
  push:
    branches:
      - main
    paths:
      - 'functions/**'
```
You can see that it will only run when you push changes on your `main` branch from your local git repository to your forked repository of this repository on GitHub. Because this is a mono-repository, meaning that there are different projects (i.e. one for the bot and one for the Azure Funtions) in this repository, the `paths` option in the `push` trigger is defined. As a result, only changes in the `functions` folder where the Azure Function project is located will trigger this action. If the local Function project does not change then there is no need to redeploy it.

Environment variables allow to define configuration values in a single place that can be accessed across the pipeline.
Under `env` the environment variable `AZURE_FUNCTIONAPP_PACKAGE_PATH` which should be the path to the Azure Function in the GitHub repository. `NODE_VERSION` defines which version of NodeJS the GitHub Action should use.

Under `jobs` in the `main_shopping-list-functions.yml` file this pipeline only defines one job that builds and deploys the Function Project. The job consists of four steps.
1. It gets the most recent code from your GitHub repositor to the machine the Action is running on.
2. The NodeJS version defined as an environment variable is installed.
3. NPM installs all dependencies fot the Function project, builds the Function project and runs any tests. Just like you would do on your local machine.
4. This is where the code, build in the previous step, is uploaded to your Azure Function in the cloud.

## Run Azure Functions Action Step
This step is where the magic happens. The Azure/functions-action is from the GitHub Actions marketplace. You tell it where to find the build artifact of the Function Project and uploads it to Azure.

Under `with` parameters for the Azure/functions-action are defined. You only need to change `app-name: 'shopping-list-functions'` by replacing it with the name of your Azure Function Resource you defined when creating it in Azure.
In the screenshot below the `app-name` would be `workshop-shopping-list`.
[[/images/Functions/AzureFunctionsAppName.jpg|Screenshot of Azure Portal with Function App resource open and red circle around the name of the Azure Function.]]

How does the GitHub Action know where to find your Azure Function in the cloud and how is it allowed to access it?
You will need to configure a GitHub secret that tells the Action how to upload to Azure through a publish profile. Inside the Action this secret is accessed through `secrets.AzureAppService_PublishProfile_656b940b97ad482e89947253b659ce0b`

# Set GitHub Secrets for Azure
GitHub needs to communicate with your Azure when running the pipeline. You need to configure this connection inside GitHub using a publish profile you get from Azure.

1. Go to the [Azure portal](https://portal.azure.com/) and navigate to your `Function App` in the resource group you created for this workshop. [[/images/Functions/AzureFunctionsAppDeploy.jpg|Screenshot of Azure Portal with Function App resource open.]]
2. With the Function App resource open you should click on the `Deployment Center` under `Deployment` in the left navigation list.
3. In the deployment center, click on the `Manage publish profile` button in the top row. [[/images/Function/AzureFunctionAppDeploymentCenter.jpg|Screenshot of Azure Portal with App Service Deployment Center for Azure Function open.]]
4. In the 'Manage Publish Profile' panel click on the `Download publish profile` button. This will download a `profile.yml` file. [[/images/Function/AzureFunctionAppServiceDeploymentCenterManagePublishProfile.jpg|Screenshot of Azure Portal with App Service Deployment Center Manage Publish Profile open and red circle around 'Download publish profile' button.]]
5. When the `profile.yml` file is downloaded you need to open it in an editor and copy its entire content.
6. In your browser navigate to your fork of this repository on GitHub.
7. Click on the `Settings` tab.
8. In the list of settings click on `Secrets`.
9. On the secrets page click on the `New repository secret` button.
[[/images/Function/FunctionGitHubSecrets.jpg|Screenshot of GitHub.com showing how to navigate to secrets page in settings. Red circle around 'New repository secret' button.]]
10. In the `Value` textbox paste the entire content of the `publish.yml` file you downloaded from Azure.
11. In the `Name` field for the secret paste `AzureAppService_PublishProfile_656b940b97ad482e89947253b659ce0b` which is how the GitHub Action references the secret.
12. Click `Add secret`.

The next time you push changes to you bot project on the main branch of your forked repository to GitHub it will trigger the GitHub Action and deploy the changes to your bot running in the cloud. 
You can try it out now by doing any change in the `functions` folder of your forked repository.
