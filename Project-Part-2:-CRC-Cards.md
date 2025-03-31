### Mood
|Responsibilities|Collaborators|
|-|-|
|Stores Emotional States|User|
|Stores a Reason|EmotionalStates|
|Stores a Trigger|SocialSituations|
|Stores a Social Situation|MoodDB|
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

### CommentsDB
|Responsibilities|Collaborators|
|-|-|
|Stores comment posted by user|User|
|Stores reference to the mood that the comment was posted on|Mood|

### Comment
|Responsibilities|Collaborators|
|-|-|
|Keeps track of the username of the commenter|CommentsDB|
|Keeps track of the mood it belongs to|Mood|
|Keeps track of the actual comment string|CommentAdapter|
|Keeps track of the date posted||

### CommentAdapter
|Responsibilities|Collaborators|
|-|-|
|Bind comments details to comments layout TextView|Comment|
|Inflate layout for RecyclerView item in feed/history/userprofiles|FeedFragment|
|Manages the data set of comments|MoodHistoryFragment|
||OtherUsersProfileFragment|
||comments (db)|
||UserDB|


### LogInFragment
|Responsibilities|Collaborators|
|-|-|
|Prompt user to input login details|UserDB|
|Redirect new users to make a new account|SignUpFragment|
|Ensure that all inputs are valid|HomeScreen|
|Pass currently logged in user primary key to other fragments|
|Return to HomeScreen after successful login|

### SignUpFragment
|Responsibilities|Collaborators|
|-|-|
|Prompt user to input credentials for their account|UserDB|
|Redirect current users to log in page|LogInFragment|
|Ensure that username doesn't already exist||
|Ensure that password is at least 8 characters long||
|Return to HomeScreen after successful account creation||


### HomeScreen (MainActivity)
|Responsibilities|Collaborators|
|-|-|
|Provide the viewer with a "feed" of moods from followers|UserDB|
|Display NavigationBar |ViewProfileScreen|
|Provide a way to pass data with other fragments|CreateMoodEventFragment|
|Allow navigation between the fragments|MoodHistoryFragment|
||FeedFragment|
||ViewLocationActivity|
||ViewProfileFragment|
||FollowingFragment|

### ViewProfileFragment
|Responsibilities|Collaborators|
|-|-|
|Display profile information|User|
|Return to the home screen once completed or exited | HomeScreen|
|Attach new mood to user| User|

### ManageFollowRequestsFragment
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
|Display (optionally) a sorted list of previously posted Moods by currently logged in user.||
|Allow user to edit their previously posted moods||
|Allow user to search for a specific mood that they have previously posted||

### ViewLocationActivity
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

### CreateMoodEventFragment
|Responsibilities|Collaborators|
|-|-|
|Generate a new mood depending on user inputs|Mood|
|Go to SelectMoodDialogFragment to allow user to select EmotionalStates|SelectMoodDialogFragment|
|Return to the home screen once completed or exited | HomeScreen|
|Attach new mood to user| User|

### SelectMoodDialogFragment
|Responsibilities|Collaborators|
|-|-|
|Allow user input for |MoodDB|
|Write to MoodDB what the final result is|CreateMoodScreen|
|Go to home screen once mood is created| HomeScreen|

### EditMoodFragment
|Responsibilities|Collaborators|
|-|-|
|Allow user to edit their mood event|Mood|
|Ensure that no fields are invalid|MoodDB|
| |User|
| |ViewHistoryScreen|

### EmotionalStates
|Responsibilities|Collaborators|
|-|-|
|Represent emotional state of user through emoticons and colours|Mood|
|Allow for colouring of mood events|User|
|||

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

### MoodProvider
|Responsibilities|Collaborators|
|-|-|
|Wait for updates in MoodDB|MoodDB|
|Update changes made locally to MoodDB|Mood|
|Update changes locally in app|

### FollowingFragment
|Responsibilities|Collaborators|
|-|-|
|Displays all the moods from users that the logged-in user is following.|
||Mood|
||MoodArrayAdapter|
||UserProfile|

### FollowRequest
|Responsibilities|Collaborators|
|-|-|
|Represent a follow request relationship|FollowRequestArrayAdapter|
|Contains the follower|followings_and_requests (db)|
|Contains the folowee||
|Contains the status of the follow request||

### FollowRequestArrayAdapter
|Responsibilities|Collaborators|
|-|-|
|Bind FollowRequest objects to FollowRequest layout TextViews|FollowRequest|
|Inflate layout for ListView item in ManageFollowRequestsFragment|ManageFollowRequestsFragment|
||UserProvider|

### OtherUsersProfileFragment
|Responsibilities|Collaborators|
|-|-|
|Displays other user profiles to current user|MoodDB|
|Manages activities that can be done on a profile|followings_and_requests|
|Sends follow requests to user|UserProfile|
|Displays moods of the user|UserProvider|

### FilterMenuDialogFragment
|Responsibilities|Collaborators|
|-|-|
|Displays the filtering menu|FeedFragment|
||MoodHistoryFragment|
||OtherUsersProfileFragment|
||EmotionalStates|
 
### ImageProvider
|Responsibilities|Collaborators|
|-|-|
|In charge of uploading images to the DB|UserDB|
||MoodDB|

### NotificationHandler
|Responsibilities|Collaborators|
|-|-|
|Handles notifications in the Main Activity|UserProfile|
|Listens for new follow requests|followings_and_requests (db)|
|Listens for accepted requests||
|Updates the DB accordingly||

### UserLocation
|Responsibilities|Collaborators|
|-|-|
|Represents a user's location associated with a mood|EmotionalStates|
||UserDB|
||MoodDB|

### UserProfile
|Responsibilities|Collaborators|
|-|-|
|Represents a user|UserDB|
|Holds the username||
|Holds the password||
|Holds the list of followers||

### UserProvider
|Responsibilities|Collaborators|
|-|-|
|Handles the following's list of the logged-in user through firestore|UserProfile|
|Handles unfollowing event|followings_and_requests (db)|
|Updates DB accordingly||
|Handles denied follow requests||
|Handles accepting a follow||

### DeleteMoodFragment
|Responsibilities|Collaborators|
|-|-|
|Handles the deletion of a mood|MoodDB|
||MoodHistoryFragment|

### MoodFiltering
|Responsibilities|Collaborators|
|-|-|
|Handles sorting of Moods|Mood|
|Applies filters|EmotionalStates|
|Remove filters|SocialSituations|
|Allows searching through keywords||

### UserMoodArrayAdapter
|Responsibilities|Collaborators|
|-|-|
|Bind other user's Mood objects to Mood layout TextViews|ImageProvider|
|Inflate layout for ListView item in OtherUsersMoodFragment|OtherUsersMoodFragment|
||UserProfile|

### ViewMoodDetailsFragment
|Responsibilities|Collaborators|
|-|-|
|Displays comments and original Mood event of a Mood event|MoodDB|
|Handles adding comments|UserDB|
|Changes toolbar colour based on Mood event|Mood|
|Displays original poster's username|UserProfile|

### FeedFragment
|Responsibilities|Collaborators|
|-|-|
|Displays all public moods to user|UserDB|
|Handles clicking on a user to display profile|MoodDB|
|Handles clicking on a mood to display Mood event and comments|MoodArrayAdapter|
||UserProfile|
||OtherUserProfileFragment|
||ViewMoodDetailsFragment|

### MapsFragment
|Responsibilities|Collaborators|
|-|-|
|Displays Mood Events based on their location|MoodDB|
|Allow filtering of Moods|UserDB|
|Display user mood and locations|UserProfile|
|Ask user to share location|UserLocation|
|Shows moods within a 5 km radius|Mood|
||MoodFiltering|