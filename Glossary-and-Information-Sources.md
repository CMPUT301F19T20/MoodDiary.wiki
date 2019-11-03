# Glossary
A **User** object represents the user of this app. Each of them has a username.

A **MoodEvent** object contains a Mood object, and some other attributes relate to that mood such as date, time, location, photo...etc. The specific mood type will be denoted in the Mood object, and that is how we distinguish Mood class and MoodEvent class.

A **FilterAdapter** object is for filtering the results when user only wants to see a specific type of mood events.

A **MoodBean** is an object only contains a mood type and its related icon image.

A **AddFriendActivity** object is the activity to send friend request from a user to another user

A **FriendRequest** object is an activity to receive friend requests from other users. It is opposite to the AddFriendActivity class.

A **DiffMood** object contains a list of all moodEvent objects, and six other lists which are happyList, sadList, angryList, stressList, worriedList, and contentList respectively. Each of them contains the MoodEvents objects that have the Mood object corresponding to its name.

A **Map** object contains a fragment of google map, and each location string of its related MoodEvent object will be shown on this map fragment. The google map API will be used.

A **SignActivity** provides access for new users sign up. Only has the function to sign up by email at this point.

A **LoginActivity** asks user to enter his/her username(email) to login to his/her personal mood list page.

A **AddMoodEventActivity** object is for adding a new MoodEvent object to a user's mood list.

A **ViewActivity** object is for seeing the details of a mood event of a user, it also contains the edit mood event functionality.

A **MoodList** is a list of moodEvent object belonging to a specific user.

A **FriendMoodList** is a list of a user's friends' mood events.

A **
# Information Sources

**Daylio** https://play.google.com/store/apps/details?id=net.daylio&hl=en

**Moodnotes** https://moodnotes.thriveport.com/

**Card Diary** https://carddiary.me/

**Uneed** https://www.uneed.com/index.html

**Google Map Api** https://developers.google.com/maps/documentation/android-sdk/intro

**Google GeoCoding** https://developers.google.com/maps/documentation/geocoding/start
