# UML
[Link to UML diagram](https://raw.githubusercontent.com/CMPUT301W17T20/Harambe/master/doc/images/uml.png)
![](https://raw.githubusercontent.com/CMPUT301W17T20/Harambe/master/doc/images/uml.png)

## Main classes
### Model:
* Mood class is the container for our moods, it includes the username of who created the mood, location of where the mood was experienced, the emotion of the mood, date of mood creation, social situation, reason for the mood, an image for the mood, along with Id and trigger strings, and all relevant getters and setters.
* User class contains a user's username, 2 lists containing following users and followed users, along with getters, setters and list adding/removal functions.
* MoodAdapter class allows us to adapt an ArrayList to a viewable format in an activity.
* MoodHolder class holds data for the MoodAdapter class to use in its views.
* UserAdapter class allows us to adapt an ArrayList to a viewable format in the Social activity.
* UserHolder class holds data for the UserAdapter class to use in its views.
* Emotion Enum holds allowed mood emotions.
* Social Situation Enum holds allowed mood social situations.

### View:
* Login is the initial activity of the app. It consists of a textfield for a username and a submit button and an image logo.
* ViewMoodList is the activity we enter right after we login/create an account. This activity shows the user a list of moods. We can also choose between viewing moods from the mood history list, or following list. Other options include filtering the mood list, going to the social tab, or showing the map. Long pressing on a user's own mood events creates a popup that allows for editing/viewing of the mood or deleting the mood. Long pressing on another user's mood event will only allow for the user to view the details of the mood event.
* ViewMood is an activity that allows us to view all the attributes of a mood, and edit them if it belongs to the user.
* TabBase is a fragment that is displayed on ViewMoodList containing the list of mood events from other people that the current user follows.
* TabHistory is a fragment that inherits from TabBase and is displayed on ViewMoodList containing the list of mood events that the current user has posted.
* SocialBase is a Basic page that contains various fragments to do with a user's profile.
* SocialUserSearch is a fragment that allows a user to search the user database for other users and then request to follow them.
* SocialRequestList is a fragment that lists all people that have requested to follow the user, and allows for the user to accept or deny them.
* SocialFollowingList is a fragment that lists all people that the user is currently following and allows for the user to unfollow them if desired.

### Controller:
* ElasticSearchController is a basic controller that implements JestDroidClient for elastic search use.
* MoodController inherits from ElasticSearchController. It holds temporary moods and multiple arrays of mood events. It includes functions to get instances of moods, add/delete moods, edit/set moods, filter the mood list and set moods.
* UserController inherits from ElasticSearchController. It holds a user, along with the user's following and follower lists. It includes functions to get instances of users, create users and getting following lists from Elastic Search.