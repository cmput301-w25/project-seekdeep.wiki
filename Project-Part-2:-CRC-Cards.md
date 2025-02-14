Work in progress CRC Cards

### Mood
|Repsonsibilities|Collaborators|
|-|-|
|Stores Emotional States|User|
|Stores a Reason|
|Stores a Trigger|
|Stores a Social Situation|
|Stores an Image of less than 65536 bytes|
|Stores a Posted Date|
|Stores a list of followers|

### User
|Repsonsibilities|Collaborators|
|-|-|
|Stores a unique username|
|Stores a date created|
|Stores a list of followers|
|Stores a list of folowees|

### UserDB
|Repsonsibilities|Collaborators|
|-|-|
|Store unique user|-|
|Store a password for each user|-|
||-|

### LoginScreen
|Repsonsibilities|Collaborators|
|-|-|
|Pass username to database for validation|UserDB|
|Pass password to database for validation|-|
|Pass captcha result to database for validation|-|