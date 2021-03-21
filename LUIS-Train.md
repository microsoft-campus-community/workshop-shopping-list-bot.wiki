## Prerequisite: This page assumes that you have a LUIS Application created. If you do not have one yet follow [the steps to build a LUIS application](LUIS-Build-Application) first.

You have defined Intents and Entities by giving LUIS example sentences of them. Now it is time to make LUIS learn from them. By training LUIS it will be able to classify intents and entities of sentences we have not provided to it directly. 

### You need to retrain LUIS every time you make changes to the intents or entities.

You start training LUIS by clicking on the 'Train' button in the upper right corner. [[/images/LUIS/LUISaiTrainButton.jpg|Screenshot of luis.ai with red circle around 'Train' button]]

Wait until you see the 'Train completed' notification. [[/images/LUIS/LUISaiTrainCompleted.jpg|Screenshot of luis.ai with 'Train completed' notification]]

Good! Now LUIS is trained on recognizing our intents and entities. Even if we give it sentences that it does not know.

If you do not believe that LUIS will recognize sentences it has never heard about convince yourself. Otherwise, you can directly move on to publishing LUIS, so it can be used.
# CONVINCE YOURSELF: [Test LUIS](LUIS-Test)

# NEXT: [Publish LUIS](LUIS-Publish)