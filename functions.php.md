##Function Name:

###getFilePrefix

####Purpose  
* Return the directory string (formed with ../) to return to the bluechip root folder.  Allows us to dynamically build link sources (directory strings in the src attribute of a tags).  This allows us to use one navbar on every page

####Usage
* getFilePrefix(__FILE__)
* The __FILE__ constant is passed to the function so that the function can know what page to use when building the prefix string


###createModal($id, $header, $body)

####Purpose
* Return HTML to create a modal box with the content passed as arguments

####Parameters
* $id
 * Id of the modal box to be created.  This is id should be the value of the href attribute that opens the modal, but it should be proceeded by a '#' character.
 * ex - \<a href="#confirmModal" data-toggle="modal"\>Subscribe!\</a\>
* $header
 * Text to be used as the title/header of the modal box
* $body
 * Text to be used in the body of the modal message box

####USAGE
* createModal('confirmModal', 'Confirmation of Subscription', 'You have been subscribed'
* There must a link/href to the modal in the page, which links to the id of the modal page, preceded by a '#' sign ("#confirmModal") and has a data-toggle="modal" attribute and value

####Notes
* see #80

####Created/Edited
* JRD 5-26-15
* JRD 5-28-15