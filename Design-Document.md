# UML
[Link to UML diagram](https://raw.githubusercontent.com/CMPUT301W17T20/Harambe/master/doc/images/uml.png)
![](https://raw.githubusercontent.com/CMPUT301W17T20/Harambe/master/doc/images/uml.png)

Main classes
Model:
* Mood class is the container for our moods, it includes the username of who created the mood, location of where the mood was experienced, the emotion of the mood, date, social situation, and reasons for the mood.
* User class contains a user's username and an ArrayList of moods they have created.
* MoodAdapter class allows us to adapt an ArrayList to a viewable format in an activity.
* MoodHolder class ????
* UserAdapter
* UserHolder class ????

View:
* Login is the initial activity of the app. It consists of a textfield for a username and a submit button
* ViewMoodList is the activity we enter right after we login. This activity shows the user a list of moods. We can also choose between viewing moods from the mood history list, or following list. Other options include filtering the mood list, going to the social tab, or showing the map. Upon viewing moods from the user's own history list, the user can edit it.
* ViewMood
* ViewOwnMood
* EditMood
* Social

Controller:
* DataController class has two methods, one that allows other classes to get a list of moods, and the other gets a list of users