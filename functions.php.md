##Function Name:

###getFilePrefix

####Purpose  
* Return the directory string (formed with ../) to return to the bluechip root folder.  Allows us to dynamically build link sources (directory strings in the src attribute of a tags).  This allows us to use one navbar on every page

####Usage
* getFilePrefix(__FILE__)
* The __FILE__ constant is passed to the function so that the function can know what page to use when building the prefix string

####Created/Edited:
* JRD 5-26-15  