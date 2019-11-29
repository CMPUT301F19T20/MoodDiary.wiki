A **MoodEvent** object contains a Mood object, and some other attributes relate to that mood such as date, time, location, photo...etc. The specific mood type will be denoted in the Mood object, and that is how we distinguish Mood class and MoodEvent class.

A **FilterAdapter** object is for filtering the results when user only wants to see a specific type of mood events.

A **MoodBean** is an object only contains a mood type and its related icon image.

A **Mood** object contains an image with correct color related to its mood string.

A **MsAdapter** is for helping to show spinner in the AddMoodEventActivity.

A **FriendMoodList** shows all friends' mood events of the current user.

A **Request** asks other users whether they can be followed by the current user.

A **SignActivity** provides access for new users sign up. Only has the function to sign up by email at this point.

A **LoginActivity** asks user to enter his/her username(email) to login to his/her personal mood list page.

A **AddMoodEventActivity** object is for adding a new MoodEvent object to a user's mood list.

A **ViewActivity** object is for seeing the details of a mood event of a user, it also contains the edit mood event functionality.

A **MoodList** is a list of moodEvent object belonging to a specific user.

A **MoodAdapter** helps to show the list of moodEvents on the screen.

A **MoodFilter** filter different moods and show them in the list

A **RequestAdapter** is used for helping showing the request list

A **HomeFragment** is the home page of the user, it shows a list of mood events of the user

A **ShareFragment** is to manage the user's followers and the people that user follows

A **sendFragment** is to send request to other users

A **FriendEventFragment** is to view the mood events of the users that the current user follow

A **MyMapFragment** is to see a map of mood events of the user

A **FriendMapFragment** is to view a map of mood events of the user's friends

A **PagerActivity** is for showing the tutorial guide pages.

A **GuidePagerAdapter** helps to fit and show the guide pages appropriately on the app screen.

A **GuideFragment** is a fragment to show the tutorial messages and images to the new users.

A **FriendMoodAdapter** helps to show user's followings' moodEvents on the app's screen.

A **NightMoodConfig** is the class to switch the app's background to night mode.

A **Database** is the function class that contains most of the methods related to database used in this project.

A **FollowerAdapter** helps to show the user's followers on the app's screen.

A **FollowAdapter** helps to show the user's following users on the app's screen.

A **Utils** is the class that read and save the Shared Fragment's settings.

A **ViewFriendActivity** is the class for showing the user's following users' moodEvents on the screen.