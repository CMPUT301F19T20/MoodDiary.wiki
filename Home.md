Welcome to the MoodDiary wiki!
This is the initial explanation of some terminologies of the project

MoodEvent: Contains a Mood object, and some other attributes relate to that mood such as date, time, location, photo...etc. The specific mood type will be denoted in the Mood object, and that is how we distinguish Mood class and MoodEvent class.

MoodFilter: A class used to filter the results when user wants some specific searching results. It contains some attributes, and we filter the searching results based on these attributes.

AddFriendActivity: The activity to send friend request from a user to another user

FriendRequest: The activity to receive friend requests from other users. It is opposite to the AddFriendActivity class.

DiffMood: Contains a list of all moodEvent objects, and six other lists which are happyList, sadList, angryList, stressList, worriedList, and contentList respectively. Each of them contains the MoodEvents objects that have the Mood object corresponding to its name.

Map: Contains a fragment of google map, and each location string of its related MoodEvent object will be shown on this map fragment. The google map API will be used.

SignActivity: The access for new users sign up. Only has the function to sign up by email at this point.