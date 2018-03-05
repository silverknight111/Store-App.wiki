## Definitions
* DOCMD: The specified command that is run to complete the related action and/or purchase
* UNDOCMD: The specified command that is run to undo the changes of the DOCMD
* PLAYER: The user/customer/player who is making the purchase
* SERVER: The Minecraft server where the DOCMD and UNDOCMD are run
* WEBSITE: The website where items can be purchased
* TRANSACTION: The entire process of completing an action to get the desired result

## Setup
### Subscription
**Options:**
* Price. Default: 0/free
* Required previous purchases. Default: none
* Required active subscriptions. Default: none
* DOCMD. No default/null. May have multiple values with specified ticks between running. 
* UNDOCMD. No default/null. May have multiple values with specified ticks between running. 

### Single Item
**Options:**
* Price. Default: 0/free
* Required previous purchases. Default: none
* Required active subscriptions. Default: none
* DOCMD. No default/null. May have multiple values with specified ticks between running. 
* UNDOCMD. No default/null. May have multiple values with specified ticks between running. 

## Case Functions
### Notes
The DOCMD and UNDOCMD are sent to the SERVER each time so that all of them can be updated easily and so that the server owner does not have to configure commands to run based on certain actions taken on the WEBSITE. Basically, it's for simplicity, which is what we're all about. 

### Subscription
**When subscribing:** Player completes the purchase process > the specified DOCMD is sent to the SERVER > the SERVER runs the specified DOCMD > the SERVER tells the WEBSITE that the action is complete > TRANSACTION complete

**When unsubscribing:** Player initiates un-subscription on an account page > the WEBSITE sends the UNDOCMD to the SERVER > the SERVER runs the UNDOCMD > the SERVER tells the WEBSITE that the action is complete > TRANSACTION complete

### Or 1
**Changes:** The DOCMD or UNDOCMD (depending on the action) is added to a database rather than being sent directly from the WEBSITE to the SERVER. The SERVER is then told to check for new data and deletes the newly added data from the database. 

**When subscribing:** Player completes the purchase process > the WEBSITE adds the specified DOCMD to the database > the WEBSITE tells the SERVER to check for new data > the SERVER gets the new data > the SERVER runs the DOCMD that was put in the database > the SERVER removes the DOCMD that was just run from the database > the SERVER tells the WEBSITE that the action is complete > TRANSACTION complete

**When unsubscribing:** Player initiates un-subscription on an account page > the WEBSITE add the specified UNDOCMD to the database > the WEBSITE tells the SERVER to check for new data > the SERVER gets the new data > the SERVER runs the UNDOCMD that was put in the database > the SERVER removes the UNDOCMD that was just run from the database > the SERVER tells the WEBSITE that the action is complete > TRANSACTION complete

### Or 2
**Changes:** Rather than the SERVER deleting the new data from the database it is simply marked as complete to keep a log of actions. 
