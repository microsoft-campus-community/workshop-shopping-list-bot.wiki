## Prerequisite: This page assumes that you forked the repository and have the `dialogs` folder open in your IDE. If you do not have it open [take a look at the basics](Bot-Basics) first.

# General Introduction into Dialogs

Since the chatbot is a participant in your messaging chat, you are interacting with it similar to a real person using dialogues. A dialog consists of a message-response pattern, i.e. an exchange of messages. Usually, a dialog is not done after one message but consists of multiple steps. You can find an example dialog in the following figure.

[[/images/Bot/BotDialog.png \| height=350px|Picture explaining dialog and dialog steps with the interaction of adding item to shopping list.]]

Internally, the bot maintains a stack of dialogs. In the beginning, the stack contains the main dialog. When receiving a message, the main dialog continues with the dialog at the top of the stack or starts a new dialog if there is none to continue. The new dialog to start depends on the message received, for example, a chat participant wants to add a new item. 

To learn how dialogs are implemented, you are going to look at `addItemDialog.ts`.

# Add Item Dialog

The goal of this dialog is to ask the user to provide all information to add a new item to the shopping list. The necessary information is a name for the item, and an optional unit describing the quantity of the item, e.g., 1 kg. 