### Mood
|Responsibilities|Collaborators|
|-|-|
|Stores Emotional States|User|
|Stores a Reason|EmotionalStates|
|Stores a Trigger|SocialSituations|
|Stores a Social Situation|
|Stores an Image of less than 65536 bytes|
|Stores a Posted Date|
|Stores a list of followers|
|Stores the user which owns this mood|
|Stores a location of this mood|

### MoodDB
|Responsibilities|Collaborators|
|-|-|
|Store moods in Firebase|Mood|
|Retrieve moods|
|Add moods|
|Remove moods|
|Edit moods|

### User
|Responsibilities|Collaborators|
|-|-|
|Stores a unique username|LoginScreen|
|Stores a date created|UserDB|
|Stores a list of followers|
|Stores a list of followees|

### UserDB
|Responsibilities|Collaborators|
|-|-|
|Store unique user in Firebase|User|
|Store a password for each user in Firebase|LoginScreen|
|Store a unique ID for each User in Firebase||
|Verify with LoginScreen to allow user to login||
|Retrieve users|
|Add users|
|Remove users|
|Edit users|

### LoginScreen
|Responsibilities|Collaborators|
|-|-|
|Pass username to database for validation/sign up|UserDB|
|Pass password to database for validation/sign up|HomeScreen|
|Go to HomeScreen after successful login|

### HomeScreen
|Responsibilities|Collaborators|
|-|-|
|Provide the viewer with a "feed" of moods from followers|UserDB|
|Connect with buttons to other views| CreateMoodScreen|
||ViewProfileScreen|

### ViewProfileScreen
|Responsibilities|Collaborators|
|-|-|
|Display profile information|User|
|Return to the home screen once completed or exited | HomeScreen|
|Attach new mood to user| User|

### ViewFollowRequestsScreen
|Responsibilities|Collaborators|
|-|-|
|Display Follow requests|User|
|Return to the home screen once completed or exited | HomeScreen|
|Communicate to UserDB to store new following relationships| UserDB|

### MoodHistoryFragment
|Responsibilities|Collaborators|
|-|-|
|Display previous Moods|User|
|Return to the home screen once completed or exited | HomeScreen|
|Communicate to MoodDB to interact with moods| MoodDB|
|Allow for mood filtering| |

### ViewLocationScreen
|Responsibilities|Collaborators|
|-|-|
|View the locations of mood events overlaid on a map|MoodDB|
|Call for ViewLocationMoodFragment on a tapped mood|ViewLocationMoodFragment|
|Filter moods from MoodDB to user specification|HomeScreen|
|Return to the home screen once completed or exited||

### ViewLocationMoodFragment
|Responsibilities|Collaborators|
|-|-|
|View mood information as a popup|MoodDB|
|Return to the LocationScreen once completed or exited|ViewLocationScreen|

### CreateMoodScreen
|Responsibilities|Collaborators|
|-|-|
|Generate a new mood depending on user inputs|Mood|
|Go to CreateMoodScreenSelectedFragment|CreateMoodScreenSelectedFragment|
|Return to the home screen once completed or exited | HomeScreen|
|Attatch new mood to user| User|

### CreateMoodScreenSelectedFragment
|Responsibilities|Collaborators|
|-|-|
|Allow user input for description of mood|MoodDB|
|Write to MoodDB what the final result is|CreateMoodScreen|
|Go to home screen once mood is created| HomeScreen|

### EditMoodFragment
|Responsibilities|Collaborators|
|-|-|
|Allow user to edit their mood event|Mood|
| |MoodDB|
| |User|
| |ViewHistoryScreen|

### EmotionalStates
|Responsibilities|Collaborators|
|-|-|
|Represent emotional state of user through emoticons and colours|Mood|
|Allow for colouring of mood events| |

### SocialSituations
|Responsibilities|Collaborators|
|-|-|
|Represent current social situation the user is posting about|Mood|
||User|

### MoodArrayAdapter
|Responsibilities|Collaborators|
|-|-|
|Bind Mood details to Mood layout TextViews|Mood|
|Inflate layout for ListView item in feed/history|EmotionalStates|
|Change background colour based on emotional state|MoodDB|
|Manages the data set of moods| |