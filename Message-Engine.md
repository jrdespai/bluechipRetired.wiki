##PURPOSE

The message engine is the workflow/process flow that allows messages for users or teams to be created and displayed in the user or team's inbox on the teamprofile and playerprofile pages.  Currently the message engine only creates and displays challenge messages (when one team challenges another team to a game).


##USAGE
###Flow
Save message (including HTML tags) into the 'body' field in the message table.  Assign the appropriate player ID (from player table) and team ID (from team table) to the playerId and teamId fields of the record.  The id's entered in these fields will dictate who the message is displayed to.  

Creating code inserts record > Message Table > teamprofile/playerprofile page queries and displays messages > Completing/deleting code > Delete record from message table

###Notes/Bugs
* The relationship between a message record and player and team records is 1 to 1. This means that each single message record in the message table can only be displayed to 0 or 1 players and 0 or 1 teams.
* The id field in the message table allows you to easily delete a message record if message id can be ascertained

##Files Affected
* schedule.php
* schedulegame.php
* functions.php
  * runQuery
  * getMessages
  * displayChallengeMessages (formerly displayMessages)
* teamprofile.php
* playerprofile.php

##Styling
The message inbox on the team profile page uses a bootstrap table to display the messages.  Each message is saved with enclosing html tr and td tags into the messages table, and then is displayed in the messages inbox.

##EDITS
* JRD - 5/20/15
* JRD - 5/21/15 - Styling inbox to be a table
* JRD - 5/26/15 - Updated for implementation of message functionality on the playerprofile page