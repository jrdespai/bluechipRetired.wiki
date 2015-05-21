##Waffle Item Number:
* \#64
 * Whenever a team name had an apostrophe in it, it was causing db failures.  
 * Inserted the mysqli_real_escape_string into PHP in schedulegame.php to check the team name returned from the DB
 * JRD 5/21/15