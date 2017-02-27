# UML
[Link to UML diagram](https://raw.githubusercontent.com/CMPUT301W17T20/Harambe/master/doc/images/uml.png)
![](https://raw.githubusercontent.com/CMPUT301W17T20/Harambe/master/doc/images/uml.png)

Main classes
Model:
* Mood class is the container for our moods, it includes the username of who created the mood, location of where the mood was experienced, the emotion of the mood, date, social situation, and reasons for the mood.
* User class contains a user's username and an ArrayList of moods they have created.
* MoodAdapter class allows us to adapt an ArrayList to a viewable format in an activity.
* MoodHolder class holds data for the MoodAdapter class to use in its views
* UserAdapter class allows us to adapt an ArrayList to a viewable format in the Social activity
* UserHolder class holds data for the UserAdapter class to use in its views

View:
* Login is the initial activity of the app. It consists of a textfield for a username and a submit button
* ViewMoodList is the activity we enter right after we login. This activity shows the user a list of moods. We can also choose between viewing moods from the mood history list, or following list. Other options include filtering the mood list, going to the social tab, or showing the map. Upon viewing moods from the user's own history list, the user can edit it.
* ViewMood is an activity that allows us to view all the attributes of a mood
* ViewOwnMood inherits from ViewMood, in addition to ViewMood, it allows use to go to an activity to edit moods
* EditMood inherits from ViewMood, allows use to edit a Mood's attributes and save it
* Social is an activity that allows the user to find other user's to follow, check their follow requests, and check their followed users

Controller:
* DataController class has two methods, one that allows other classes to get a list of moods, and the other gets a list of users