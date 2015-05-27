##PURPOSE

The message engine is the workflow/process flow that allows messages for users or teams to be created and displayed in the user or team's inbox on the teamprofile and playerprofile pages.  Currently the message engine only creates and displays challenge messages (when one team challenges another team to a game).


##USAGE

###Functions

####insertMessage(body, linkString, buttonText, player, team, conn)
* This will insert a message into the message table with the passed arguements and structure it appropriately for the message inbox

#####Parameters:
* body
 * This is the string that will be displayed in the message body in the inbox
* linkString
 * All messages should come with a button that is a link to an action or form.  The link string is passed in this varible
* buttonText
 * Text to be displayed on the button
* player
 * Player ID of the player that the message is intended for.  If no player is to receive the message, pass an empty string -- ''
* team
 * Team ID of the team that the message is intended for.  If no team is to receive the message, pass an empty string -- ''
* conn
 * Database connection variable

####deleteMessage(messageID, conn)
* This will delete the message with the id passed as an argument from the message table

#####Parameters:
* messageId
 * Message ID of the message to be deleted
* conn
 * database connection variable

####getMessages

####displayChallengeMessages (formerly displayMessages)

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
* teamprofile.php
* playerprofile.php
* adduserteam.php
* declineuserteam.php
* sendplayerrequest.php
* findteam.php
*confirmaddplayer.php

##Styling
The message inbox on the team profile page uses a bootstrap table to display the messages.  Each message is saved with enclosing html tr and td tags into the messages table, and then is displayed in the messages inbox.  There is some custom styling in styles.css

##EDITS
* JRD - 5/20/15
* JRD - 5/21/15 - Styling inbox to be a table
* JRD - 5/26/15 - Updated for implementation of message functionality on the playerprofile page
* JRD - 5/27/15 - Addition of insertMessage and deleteMessage functions