##Waffle Item Number:
* \#64
 * Whenever a team name had an apostrophe in it, it was causing db failures.  
 * Inserted the mysqli_real_escape_string into PHP in schedulegame.php to check the team name returned from the DB
 * JRD - 5/21/15
* \#66
 * The captain username was getting stored in the team record in the team table rather than the player ID of the captain.  It seems like best practice to store the captain ID rather than the username.
 * This will also aid in the playerprofile message inbox creation
* \#67
 * There was no way to navigate to registerteam.php
 * I just added a button that links to registerteam.php on the findteam.php page
 * JRD - 5/21/15