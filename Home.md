Welcome to the workshop-shopping-list-bot wiki!

[[/images/bit_chatbot_flat.png \| height=550px|Cloud Advocat Bit as chatbot.]]

Chatbots are applications with which communication can take place via text input, the so-called messages. Messages can contain commands and queries that the chatbot should execute. In this way, various tasks can be carried out by the bot. The bot interacts with the chat participants in a dialogue system to request all the information it needs to complete the task.

In this workshop, you will learn the basics of chatbots built with the help of the Microsoft Bot Framework. The chatbot represents an interface for intelligent shared shopping lists. The bot can participate in direct chats as well as in group chats. To enable a more intelligent understanding of the text input, the chatbot is connected to the LUIS API. LUIS can analyze the messages of the chat participant with natural language processing (NLP) and identify the target of the message and the entities included.

The persistence of the shopping lists is performed by Azure Functions, storing the data in a CosmosDB. In doing so, the Azure Functions form a uniform interface that abstracts the actual data management. The choice of the actual database technology is thus abstracted from the chatbot's point of view.

You should have basic knowledge of TypeScript. Additionally, you will need an Azure subscription. In case you are a student, you can sign up for [Azure4Students](https://azure.microsoft.com/en-us/free/students/) to get a subscription with 100 USD. However, the subscription is only needed to have an account. All services used in this workshop can be deployed and tested using a free tier.

The workshop consists of four building blocks that together form the intelligent shopping list bot: (1) LUIS, (2) CosmosDB, (3) Azure Functions, and (4) Bot. This wiki describes all four building blocks and is structured as follows:

* LUIS
    * [Create a LUIS Language Understanding Service in Azure](LUIS-Create-in-Azure)
    * [Create your domain-specific LUIS application](LUIS-Build-Application)
    * [Train your LUIS application](LUIS-Train)
    * [Test your trained LUIS application](LUIS-Test)
    * [Publish the LUIS application](LUIS-Publish)
* CosmosDB
    * [Create a CosmosDB in Azure](Cosmos-DB-Create-in-Azure)
* Azure Functions
    * [Azure Functions Basics](azure-functions-basics)
    * [Access CosmosDB in your Azure Function](Azure-Functions-Cosmos-DB-access)
    * [Configure your Azure Function to use CosmosDB when running the Function locally](Azure-Functions-Cosmos-DB-Configuration-locally)
    * [Create a new Azure Function in your project](Azure-Functions-Create-Function-in-VS-Code)
    * [Implement the `AddItem` Function](Azure-Functions-Implement-Add-Item)
    * [Create an Azure Functions resource in Azure](Azure-Functions-Resource-Create-in-Azure)
    * [Configure your Azure Functions in the Azure portal](Azure-Functions-Configuration-in-Azure)
    * [CI pipeline for your Azure Functions](Azure-Functions-Continuous-Delivery)
* Bot
    * [Bot Basics](Bot-Basics)
    * [Understand Bot Dialogs](Bot-Dialog)
    * [Call the Shopping List API from your bot](Bot-Calling-Shopping-List-API)
    * [Bot Core](Bot-Core)
    * [Adaptive Cards](Adaptive-Cards)
    * [Use Adaptive Cards in your bot](Adaptive-Cards-with-Bots)
    * [Test your bot locally](Bot-Test-Locally)
    * [Deploy your bot](Bot-Deployment)
    * [Continuous Delivery for your bot](Bot-Continuous-Delivery)
    * [Configure your bot in Azure](Bot-Configuration-in-Azure)
    * [Different channels to include your bot](Bot-Channels)
    * [Add your bot to Microsoft Teams](bot-channels-add-teams)

Please start with [creating a LUIS Language Understanding Service in Azure](LUIS-Create-in-Azure) to begin with the workshop.
Have fun conduction or participating in this workshop! 😊 You are welcome to provide any feedback to us.

