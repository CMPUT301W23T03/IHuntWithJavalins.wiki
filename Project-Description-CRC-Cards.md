# QRCode
## QRCode
|Responsibilities|Collaborators|
|----------------|-------------|
|Keep a relatively unique visual representation of QRCode| Player|
|Keep a human readable name representation of QRCode| |
|Keep a photo of QRCode item/location(Optional)| |
|Keep geolocation of QRCode(Optional)| |
|Keep calculated score of QRCode| |
|Keep comments on QRCode from Players| |
## QRCodeActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Displays the data in QRCode from QRCodeList from QRCodeController|QRCodeController|
|Displays a button for deleting a QRCode from the Player(on click brings up a fragment for deletion validation). PlayerController handles deletion of QRCode from Player and if no Player has QRCode, QRCodeController handles deletion from database|PlayerController|
|Displays a button for commenting on a QRCode(on click brings up a fragment for comment addition and confirmation). QRCodeController handles the addition|Code|
| |Player|
## QRCodeController
|Responsibilities|Collaborators|
|----------------|-------------|
|Stores a QRCodeList on each QRCode in QRCodeDB|QRCodeDB|
|Add/Delete QRCode item from QRCodeDB and updates QRCodeList and QRCodeActivity accordingly|QRCode|
|Adds comments from Player to QRCode item in QRCodeDB and updates QRCodeList and QRCodeActivity accordingly|QRCodeActivity|
## QRCodeDB
|Responsibilities|Collaborators|
|----------------|-------------|
|||

# Player


