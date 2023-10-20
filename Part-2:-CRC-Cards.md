### Item
|Responsibilities|Collaborators|
|---|---|
|Keeps a description of the item|   |
|Keeps the date of purchase/acquisition|   |
|Keeps the make of the item|   |
|Keeps the model of the item|   |
|Keeps the serial number|   |
|Keeps the estimated value|   |
|Keeps a comment on the item|   |
|Keeps pictures of the item|   |
|Keeps tags for the item|   |

### ItemDB
|Responsibilities|Collaborators|
|---|---|
|Create a new item with description, make, model, serial number, estimated value, comment, pictures and tags in the Firebase Firestore database|Item|
|Update the values of an item in the Firebase Firestore database|   |
|Read the values of an item in the Firebase Firestore database| |
|Delete an item in the Firebase Firestore database||

### AddItemActivity
|Responsibilities|Collaborators|
|---|---|
|Gets description, make, model, serial number, estimated value and comment of a new item|Item|
|Commits the item to ItemDB|ItemDB|
|Redirect to the ScanBarcodeActivity and gets the serial number and description if it was possible to scan a barcode |ScanBarcodeActivity|
|Fills the serial number and description fields from the passed information||

### ScanBarcodeActivity
|Responsibilities|Collaborators|
|---|---|
|Scans a barcode|AddItemActivity |
|Gets the serial number and description from the scanned barcode|   |
|Returns back to AddItemActivity while passing the serial number and description| |

### TagsList
|Responsibilities|Collaborators|
|---|---|
|Creates a new list to store user created tags|ItemDB |
| | |

### TagsActivity
|Responsibilities|Collaborators|
|---|---|
| Displays all the tags created by the user | TagList |
| Displays add button to type a tag name and add to tag list |  |

### AddTag
|Responsibilities|Collaborators|
|---|---|
| Enables the user to type in a tag name  |   |
| Displays a save button to save tag user created  |   |

### SelectTags
|Responsibilities|Collaborators|
|---|---|
| Enables the user to select one or more tags to an item  | TagList  |


### Profile
|Responsibilities|Collaborators|
|---|---|
| Stores user’s created unique username |   |

### ListViewActivity
|Responsibilities|Collaborators|
|---|---|
|Displays the items in ItemDB   |ItemDB   |
|Display a button to create and add another item to the list   |AddItemActivity   |
|Display a button to filter the items of the list by tags or keywords |		|
|Display a button to sort the items of the list by tags, date, description, make or estimated value||
|Display the total estimated cost of all items in the list | |
|Each item of the list is clickable and will send direct user to a more detailed view of the item | |

### PhotoGalleryActivity
|Responsibilities|Collaborators|
|---|---|
|Display a list of photos attached to the current item   |CameraActivity   |
|Display a button for taking pictures to attach to the item using the phone’s camera  |AddTagsActivity or EditItemActivity   |
|Display a button for returning to the previous activity, either edit or add activity|  |
|Display a button for continuing to the next activity, either the edit or add tags activity |  |

### SortFragment
|Responsibilities|Collaborators|
|---|---|
|Display a pop-up for sorting the item list by different criteria   |ItemDB   |
|Sort list by user selected criteria, including tags, date, description, make or estimated value   |    |

### FilterFragment
|Responsibilities|Collaborators|
|---|---|
|Display a pop-up for filtering the item list by different criteria   |ItemDB   |
|Filter list by user selected criteria, including tags, date, description or make   | |

### CaptureActivity
|Responsibilities|Collaborators|
|---|---|
|Accesses the phone’s camera to take a picture   |ItemDB   |
|Allows user to save the photo to the relevant item   ||

### EditActivity
|Responsibilities|Collaborators|
|---|---|
|Displays Editable text boxes user can interact with to change the values of an item   |PhotoGalleryActivity    |
|Displays all the tags attached to the current item, user can click on a tag to remove it   |ListActivity    |
|Displays a button for adding additional tags to an item | |
|Displays all the photos attached to the current item using a slideshow like system to view a single image at a time. User can select photos to remove | |
|Displays a button for navigating to the photo gallery | |
|Displays a button for returning to the ListActivity | |

### CustomItemAdaptor
|Responsibilities|Collaborators|
|---|---|
| Get ahold of the Particular item to display it  | ItemDB |


### CustomPictureAdapter
|Responsibilities|Collaborators|
|---|---|
| Get ahold of the particular photograph to display it | Item |

### WelcomeActivity
|Responsibilities|Collaborators|
|---|---|
| Displays a button for navigating to the sign up screen | LoginActivity |
| Displays a button for navigating to the Login screen | SignupActivity |
| Displays a button for logging in using google authenticator | |

### LoginActivity
|Responsibilities|Collaborators|
|---|---|
| retrieves a username and password from user | ListActivity |
| compares the provided information against firebase to ensure the account exists | |
| Displays a button for confirming log in information | |

### SignupActivity
|Responsibilities|Collaborators|
|---|---|
| allows the user to create a username and password, as well as enter a email | ListActivity |
| displays a confirm button that navigates the user to the listActivity and sends the provided information to the firebase | |

