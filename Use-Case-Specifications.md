# User stories detailing rationale
## Player
| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 01.01.01 |
| Description   | As a player, I want to add new QR codes to my account. |

| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 01.02.01 |
| Description   | As a player, I want to see what QR codes I have added to my account. |

| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 01.03.01 |
| Description   | As a player, I want to remove QR codes from my account. |

| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 01.04.01 |
| Description   | As a player, I want to see my highest and lowest scoring QR codes. |

| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 01.05.01 |
| Description   | As a player, I want to see the sum of scores of QR codes that I have scanned. |

| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 01.06.01 |
| Description   | As a player, I want to see the total number of QR codes that I have scanned. |

| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 01.07.01 |
| Description   | As a player, I want to see other player’s profiles. |

## Game QR Codes
| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 02.01.01 |
| Description   | As a player, I want to be able to scan QR codes and record a photo of the location or object, and the geolocation of the location or object. |

| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 02.02.01 |
| Description   | As a player, I want to be able to comment on QR codes. |

| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 02.03.01 |
| Description   | As a player, I want to be able to browse QR codes that other players have scanned. |

| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 02.04.01 |
| Description   | As a player, I want to see that other players have scanned the same QR code. |

| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 02.05.01 |
| Description   | As a player, I want QR codes to have a unique human readable name. |

| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 02.06.01 |
| Description   | As a player, I want to see a visual representation of a QR code relatively unique to that QR code. |

## Player profile
| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 04.01.01 |
| Description   | As a player, I want a profile with a unique username and my contact information. |

| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 04.02.01  |
| Description   | As a player, I do not want to log into my application using a username and password as my device can identify me. |

## Searching
| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 05.01.01  |
| Description   | As a player, I want to search for other players by username. |

| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 05.02.01  |
| Description   | As a player, I want to search for nearby QR codes by using geolocation. |

## Location
| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 06.01.01  |
| Description   | As a player, I want to see a map of geo-locations of nearby QR codes. |

## Scoring
| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 07.01.01  |
| Description   | As a player, I want to see game-wide high scores of all players. |

| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 07.02.01  |
| Description   | As a player, I want an estimate of my ranking for the highest scoring unique QR code. |

## Privacy
| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 08.01.01  |
| Description   | As a player, I don’t want the actual code recorded. E.g., so I can scan and score my vaccine passport. |

| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 08.02.01  |
| Description   | As a player, I want to be able to decline recording geolocation for privacy reasons. |

## Owner
| Type        | Description  | 
| ------------|:-------------|
| User Story ID | US 09.01.01 |
| Description   | As an owner, I don’t want to store big images online. |

## Use Cases
| Type        | Description  | 
| ------------|:-------------|
| User Case | UC XX.XX.XX |
| Use Case Name   | XXXXX |
| Participating Actors | XXXXX |
| Goal   | XXXXX |
| Trigger   | XXXXX |
| Precondition   | XXXXX |
| Postcondition   | XXXXX |
| Basic Flow   | XXXXX |

| Type        | Description  | 
| ------------|:-------------|
| User Case | UC 01.01.01 |
| Use Case Name   | Adding QR codes to the account |
| Participating Actors | Player |
| Goal   | The is able to add QR codes to their account |
| Trigger   | The player clicks the button to add a new QR code |
| Precondition   | The player has an account and a usable camera on their mobile phone |
| Postcondition   | The player's account now has a new QR code added |
| Basic Flow   | <ol><li>The player selects "Add Code"</li><li>The player aligns their phone's camera to the QR code they want to scan </li><li>The game reads the QR code and displays a message to add it to the players account</li><li>After confirmation, the QR code is added to the players account</li></ol>|

| Type        | Description  | 
| ------------|:-------------|
| User Case | UC 01.02.01 |
| Use Case Name   | Viewing added QR codes |
| Participating Actors | Player |
| Goal   | The player is able to view the QR codes added to their account |
| Trigger   | The player selects the option to view their account details |
| Precondition   | The player is logged into their account and has added QR codes |
| Postcondition   | The player is able to view all the QR codes they have added to their account |
| Basic Flow   | <ol><li>The player selects the option to view their account details</li><li>The game displays a list of all the QR codes that have been scanned by the player</li></ol>|

| Type        | Description  | 
| ------------|:-------------|
| User Case | UC 01.03.01 |
| Use Case Name   | Removing QR codes |
| Participating Actors | Player |
| Goal   | The player is able to remove QR codes |
| Trigger   | The player selects the option to remove a QR code on their account page |
| Precondition   | The player is logged into their account and has added QR codes |
| Postcondition   | The player is able view an updated list of their QR codes that excludes removed ones |
| Basic Flow   | <ol><li>The player navigates to their account page</li><li>The player selects the option to remove QR codes</li><li>The game displays a list of all the QR codes that have been scanned by the player</li><li>The player selects the QR code(s) they want to remove</li><li>The player confirms that they want to remove the codes</li><li>The game removes the QR codes from the associated database for the players account</li></ol>|

| Type        | Description  | 
| ------------|:-------------|
| User Case | UC 01.07.01 |
| Use Case Name   | View profiles of other players |
| Participating Actors | Player |
| Goal   | The player  |
| Trigger   | The player selects the option to remove a QR code on their account page |
| Precondition   | The player is logged into their account and has added QR codes |
| Postcondition   | The player is able view an updated list of their QR codes that excludes removed ones |
| Basic Flow   | <ol><li>The player navigates to their account page</li><li>The player selects the option to remove QR codes</li><li>The game displays a list of all the QR codes that have been scanned by the player</li><li>The player selects the QR code(s) they want to remove</li><li>The player confirms that they want to remove the codes</li><li>The game removes the QR codes from the associated database for the players account</li></ol>|

