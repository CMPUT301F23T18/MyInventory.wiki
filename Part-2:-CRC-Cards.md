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


|Responsibilities|Collaborators|
|---|---|
|   |   |
|   |   |

|Responsibilities|Collaborators|
|---|---|
|   |   |
|   |   |

|Responsibilities|Collaborators|
|---|---|
|   |   |
|   |   |

|Responsibilities|Collaborators|
|---|---|
|   |   |
|   |   |

|Responsibilities|Collaborators|
|---|---|
|   |   |
|   |   |

|Responsibilities|Collaborators|
|---|---|
|   |   |
|   |   |

|Responsibilities|Collaborators|
|---|---|
|   |   |
|   |   |

|Responsibilities|Collaborators|
|---|---|
|   |   |
|   |   |

|Responsibilities|Collaborators|
|---|---|
|   |   |
|   |   |

|Responsibilities|Collaborators|
|---|---|
|   |   |
|   |   |

|Responsibilities|Collaborators|
|---|---|
|   |   |
|   |   |

|Responsibilities|Collaborators|
|---|---|
|   |   |
|   |   |

|Responsibilities|Collaborators|
|---|---|
|   |   |
|   |   |