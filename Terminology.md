A **MoodEvent** object contains a Mood object, and some other attributes relate to that mood such as date, time, location, photo...etc. The specific mood type will be denoted in the Mood object, and that is how we distinguish Mood class and MoodEvent class.

A **FilterAdapter** object is for filtering the results when user only wants to see a specific type of mood events.

A **MoodBean** is an object only contains a mood type and its related icon image.

A **AddFriendActivity** object is the activity to send friend request from a user to another user

A **FriendRequest** object is an activity to receive friend requests from other users. It is opposite to the AddFriendActivity class.

A **MsAdapter** is for helping to show spinner in the AddMoodEventActivity.


A **FriendMoodList** shows all friends' mood events of the current user.

A **Request** asks other users whether they can be followed by the current user.

A **SignActivity** provides access for new users sign up. Only has the function to sign up by email at this point.

A **LoginActivity** asks user to enter his/her username(email) to login to his/her personal mood list page.

A **AddMoodEventActivity** object is for adding a new MoodEvent object to a user's mood list.

A **ViewActivity** object is for seeing the details of a mood event of a user, it also contains the edit mood event functionality.

A **MoodList** is a list of moodEvent object belonging to a specific user.

A **MoodFilter** filter different moods and show them in the list

A **RequestAdapter** is used for helping showing the request list

A **HomeFragment** is the home page of the user, it shows a list of mood events of the user

A **ShareFragment** is to manage the user's followers and the people that user follows

A **sendFragment** is to send request to other users

A **FriendEventFragment** is to view the mood events of the users that the current user follow

A **MyMapFragment** is to see a map of mood events of the user

A **FriendMapFragment** is to view a map of mood events of the user's friends