# Training the LUIS application
## Prerequisite: This page assumes that you have a LUIS (Language Understanding) resource up and running in Azure. If you do not have one yet follow [the steps to create one](Creating-LUIS-in-Azure) first.
### Now we are going to train our LUIS model so that we can use it to predict what action (add/remove/mark/unmark item to/from/in shopping list, get all items in shopping list and remove all items from shopping list) the user wants the bot to perform (intents). We are also going to train the LUIS model so that it can extract entities from a message. Entities are domain specific. For us we will define entities like the name of an item and the unit (i.e. 1 kg, 2 pounds) for an item. This will enable our bot to know what the chat participant wants (intents) and what the input (entities) for the specific action on the shopping list is.

1. Go to [Luis.ai](https://www.luis.ai/) in your browser.
2. Click on 'Login / Sign up' and login with the Microsoft Account you used to create the Language Understanding resource in Azure. [[/images/LUISaiLandingPage.jpg|Screenshot of luis.ai landing page. Red circles around 'Login / Sign up' and 'Sign in' buttons]]
3. You are greeted with a prompt. Select your Azure subscription you used to create the language understanding resource previously. Under the 'Authoring resource' dropdown you should select the '<NAME_OF_YOUR_LUIS_APPLICATION>-Authoring' resource you created previously. Click on 'Done'. [[/images/LUISaiChooseAuthoringResource.jpg|Screenshot of luis.ai prompt to select Azure Subscription and LUIS authoring resource]]
4. If you want to create the LUIS application yourself continue with the next step. Instead, you can also take the easy route. 

5. The following steps are for when you want to create the LUIS application from scratch and did not import it from JSON. Create a new LUIS application by clicking the '+ New app' button. [[/images/LUISaiNewAppButton.jpg|Screenshot of luis.ai 'Conversation App' page with red circle around '+ New app' button.]]
6. In the 'Create new app' prompt enter a new name for you LUIS application, for example 'Shopping List'. For culture we are going to use 'English'. The culture tells LUIS what language it can expect for the messages we will send to it. You could use a different culture. However, this will be more work for you later because you will need to remember to translate some of the other parts, we are going to do. Add a small description to your app. Lastly, select the prediction resource we created earlier from the dropdown. When everything is filled out click 'Done'. [[/images/LUISaiCreateNewApp.jpg|Screenshot of luis.ai prompt to create a new LUIS application]]
7. After the LUIS application is created it will open automatically. You can click through the getting started documentation or close it.
8. We are going to start creating all the entities we are going to need for the bot. To do so click on 'Entities' in the left side navigation. [[/images/LUISaiShoppingListEntitiesHighlighted.jpg|Screenshot of luis.ai with red arrow pointing to 'Entities' in left side navigation]]
9.

## Easy path: import our LUIS application
This is the quickest way to create the LUIS application to use with the shopping list bot. If you are short on time this way is for you. Import the complete LUIS application and be done with the LUIS application.
1. To do so select 'Import as JSON' from the dropdown menu right to '+ New app'. [[/images/LUISaiImportJSON.jpg|Screenshot of luis.ai application list. Red arrow pointing at 'Import as JSON' in dropdown next to '+ New app']]
2. When the 'Import new app' prompt is open upload the exported [LUIS JSON from our repository] (../blob/master/luis-shopping-list-app/Shopping-List.json). Give it a name, for example 'Shopping List'.
[[/images/LUISaiImportNewApp.jpg|Screenshot of luis.ai prompt to import LUIS app from JSON]]
3. Now you are ready to move on to the next part of the workshop. You can find the link to it on the bottom of the page.

***

## Prebuilt intents
This is the second of three ways to create the LUIS application to use with the shopping list bot. We will start with prebuilt intents LUIS provides. Afterwards we will need to add some more intents.
1. Create a new LUIS application by clicking the '+ New app' button. [[/images/LUISaiNewAppButton.jpg|Screenshot of luis.ai 'Conversation App' page with red circle around '+ New app' button.]]
2. Create new app
    * In the 'Create new app' prompt enter a new name for you LUIS application, for example 'Shopping List'. 
    * For culture we are going to use 'English'. The culture tells LUIS what language it can expect for the messages we will send to it. You could use a different culture. However, this will be more work for you later because you will need to remember to translate some of the other parts, we are going to do. 
    * Add a small description to your app.
    * Lastly, select the prediction resource we created earlier from the dropdown.
    * When everything is filled out click 'Done'. 
[[/images/LUISaiCreateNewApp.jpg|Screenshot of luis.ai prompt to create a new LUIS application]]
3. After the LUIS application is created it will open automatically. You can click through the getting started documentation or close it.

LUIS provides prebuilt intents and entities that can be used if they fit your domain. Lucky us, it has some prebuilt intents for TODO which are like what we want LUIS to recognize for our shopping list bot. So, we will use them.
1. Click on the '+ Add prebuilt domain intent' button, which will show you all the available prebuilt intents.
[[/images/LUISaiPrebuiltIntents.jpg|Screenshot of luis.ai Intents page with red circle around '+ Add prebuilt domain intent' button]]
2. Type 'Todo' in the search bar of the 'Add prebuilt domain models' prompt. Of the prebuilt intents select 'ToDo.AddToDo', 'ToDo.DeleteToDo', 'ToDo.MarkToDo' and 'ToDo.ShowToDo'. When you have the four checkboxes selected click 'Done'.
[[/images/LUISaiAddPrebuiltIntents.jpg|Screenshot of luis.ai Add prebuilt domain models with 'Todo' entered in the search bar and 'ToDo.AddToDo', 'ToDo.DeleteToDo', 'ToDo.MarkToDo' and 'ToDo.ShowToDo' selected in the list of available prebuilt intents.]]
3. You should now see the four prebuilt intents and the 'None' intent in the list. 
4. We need to rename the four prebuilt intents so they match with the naming we use in our bot for them. We will rename 'ToDo.AddToDo' to 'AddItem', 'ToDo.DeleteToDo' to 'Remove Item', 'ToDo.MarkToDo' to 'MarkItem' and 'ToDo.ShowToDo' to 'GetAll'.
   * Set the checkbox in front of one prebuilt intent. 
   * Click 'Rename' button. It is in the row with the search bar.
   * In the 'Rename Intent' Name field enter the new name and click 'Done'
   * Repeat step 4. until you have all four prebuilt intents renamed.
    [[/images/LUISaiIntentsRenameAddToDo.jpg|Screenshot of luis.ai Intents page with checkbo in front of 'ToDo.AddToDo' selected and red circle around 'Rename' button.]]
5. Now we navigate to the Entities page by clicking on 'Entities' in the left navigation list.
[[/images/LUISaiPrebuiltIntentsEntitiesHighlighted.jpg|Screenshot of luis.ai Intents page with red arrow pointing to 'Entities' in left side navigation list]]
6. We see that three prebuilt entities have been added with the prebuilt intents we added. If your entities list is empty refreshing the website should help. We are going to rename 'ToDo.TaskContent' to 'ItemName' and 'ToDo.TaskContent.Any' to 'ItemName.Any'. We do so with the same steps as for renaming the intents. After renaming your Entities page should look like the following. [[/images/LUISaiPrebuiltEntitiesRename.jpg|Screenshot of luis.ai Entities page with 'ItemName', 'ItemName.Any' and 'ordinal' entities.]]
7. Now we have a great starting point of intents and entities, which we can extend by adding our own intents and entities specific to our shopping list bot functionality. For this you will need to follow the remaining steps starting at number [TODO] of the third way of creating the LUIS application by hand.

***

## LUIS application from scratch
This is the third way for creating our LUIS application. We will create all our intents and entities by hand.