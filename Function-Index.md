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

### S
