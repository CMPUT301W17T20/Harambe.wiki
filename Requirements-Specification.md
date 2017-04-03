# Glossary and Information Sources:

Terms| Definitions
---|---
**Administrator**| Oversees the participant events and makes sure that certain guidelines are followed by the participant.
**Emoticon**| A picture representation of a facial expression 
**Emotional State**| A state of an individual's emotions
**Map**| A graphical representation of an area of land showing physical features.
**Mood**| A state of mind. In the app it will be defined as anger, confusion, disgust, fear, happiness, sadness, shame and surprise.
**Online**| a state of a mobile phone connected to the Internet.
**Offline**| a state of a mobile phone not connected to the Internet.
**Participant**| The base user that can create and access mood events that relate to them. They are given the ability to view other participant's mood events.
**Permission**| To allow something to happen.
**Synchronized**| To be up to date.
**Trigger**| an event that causes an emotional event to occur to a participant.

# External References:
Android Clock App - https://play.google.com/store/apps/details?id=com.google.android.deskclock&hl=en

Our UI is referenced off the Android Clock App and how the UI is laid out to switch between activities from one screen. For example, switching from history, followers and following from the main screen of the application. 

# Uses Cases:

### Use case 1 - US 01.01.01

#### As a participant, I want to add a mood event to my mood history, each event with the current date and time, a required emotional state, optional trigger, and optional social situation.

Requirements| Content
---|---
Use Case Name| AddMood
Participants(s)| participant
Goal| The user can add moods to their mood history
Trigger| user chooses to add a mood
Precondition| participant registered for an account
Postcondition| User successfully adds a mood that is visible in their mood history
General Flow|1. Choose Add Mood<br>2. Enter Details<br>3. Save and return
Exceptions| Cannot add mood due to missing| emotional state.
Tests| Can the users add moods to their mood history?


### Use case 2 - US 01.02.01
#### As a participant, I want the emotional states to include at least| anger, confusion, disgust, fear, happiness, sadness, shame, and surprise.  

Requirements| Content
---|---
Use Case Name| IncludeEmote
Participants(s)| participant
Goal| include emotional states
Trigger| user include emotional states when adding Mood
Precondition| user adding mood
Postcondition| emotional state added to Mood
General Flow| 1. Choose add Mood<br>2. Choose add Emotional state<br>3. Choose Emotional state<br>4. Post Mood
Exceptions| No emotional state chosen
Tests| Can the users choose emotional states and include Mood when adding Mood?


### Use case 3 - US 01.03.01
#### As a participant, I want consistent emoticons and colors to depict and distinguish the emotional states in any view.

Requirements| Content
---|---
Use Case Name| SimilarEmote
Participants(s)| participant
Goal| an emotional state stay identical in every view
Trigger| switch view
Precondition| emotional state exists
Postcondition| After switching views, the emotional state doesn’t change
General Flow|1. View some Mood with emotional state<br>2. Switch view<br>3. Emotional state remain unchanged
Exceptions| Moods view are not shown with identical colors 
Tests| Can the users make emotional state be identical？
 

### Use case 4 - US 01.04.01
#### As a participant, I want to view a given mood event and all its available details.

Requirements| Content
---|---
Use Case Name| ViewMoodDetails
Participants(s)| participant
Goal| the participant can view mood details
Trigger| the participant selects a mood event in their mood history
Precondition| the mood event exists
Postcondition| a mood’s details is shown
General Flow|1. Choose a Mood<br>2. Show details of that Mood
Exceptions| Empty mood list
Tests| Can the users view a mood’s details?



## Use case 5 - US 01.05.01
#### As a participant, I want to edit the details of a given mood event of mine.

Requirements| Content
---|---
Use Case Name| EditMoodDetails
Participants(s)| participant
Goal| the participant can edit mood details
Trigger| the participant selects a mood event in their mood history and chooses to edit
Precondition| the mood event exists
Postcondition| the mood is edited with new details
General Flow|1. Choose a Mood that belong to that participant<br>2. Show details of that Mood<br>3. Choose the option to modify the Mood<br>4. Save and return
Exceptions| Edited moods can not be saved
Tests| Can the users edit mood’s details and save it?


## Use case 6 - US 01.06.01
#### As a participant, I want to delete a given mood event of mine.

Requirements| Content
---|---
Use Case Name| DeleteMoodDetails
Participants(s)| participant
Goal| the participant can delete mood events
Trigger| the participant selects a mood event in their mood history and chooses to delete
Precondition| the mood event exists
Postcondition| the mood event is deleted
General Flow|1. Choose a Mood that is the participant's<br>2. Show detail of the mood<br>3. Choose delete<br>4. Return
Exceptions| Moods cannot be removed from history list
Tests|Can the users choose a previous mood and delete it?

## Use case 7 - US 02.01.01
#### As a participant, I want to express the reason why for a mood event using a brief textual explanation (no more than 20 characters or 3 words).

Requirements| Content
---|---
Use Case Name| AddTextReason
Participants(s)| participant
Goal| the participant can add a textual reason for their mood
Trigger| participant edits their mood and chooses to add a textual reason
Precondition| the mood event exists
Postcondition| a textual reason for the mood is added
General Flow|1. Choose Add Mood<br>2. Enter reasons in text box<br>3. Save and return
Exceptions| Explanation exceeds 20 characters or 3 words
Tests|Can the users add a textual reason when adding mood?

## Use case 8 - US 02.02.01 and US 02.03.01
#### As a participant, I want to express the reason why for a mood event using a photograph.
#### As a system administrator, I want the storage for each photographic image to be under 65536 bytes.

Requirements| Content
---|---
Use Case Name| AddPhotographReason 
Participants(s)| participant
Goal| the participant can add a picture as the reason for their mood
Trigger| participant edits their mood and chooses to add a photographic reason
Precondition| the mood event exists
Postcondition| a photographic reason for the mood is added
General Flow|1. Choose Add Mood<br>2. Choose Add picture<br>3. Pick Picture<br>4. Save and return
Exceptions| Image is not under 65536 bytes
Tests| Can the users add a picture as their reason for their mood?

## Use case 9 - US 02.04.01
#### As a participant, I want to specify the social situation for a mood event to be one of| alone, with one other person, with two to several people, or with a crowd.

Requirements| Content
---|---
Use Case Name| AddSocialSituation 
Participants(s)| participant
Goal| the participant can add a picture as the reason for their mood
Trigger| participant edits their mood and chooses to add a social situation for their mood
Precondition| the mood event exists
Postcondition| a social situation for the mood is added
General Flow|1. Choose add Mood<br>2. Choose social situation<br>3. Choose a situation<br>4. Save and return
Exceptions| No situaton added with picture
Tests| Can the users add a social situation as the reason for their mood?

## Profile
## Use case 10 - US 03.01.01
#### As a user, I want a profile with a unique username.

Requirements| Content
---|---
Use Case Name| CreateProfile
Participants(s)| participant
Goal| the participant can create a profile
Trigger| participant chooses create a profile from the main screen
Precondition| the chosen username is unique
Postcondition| a profile is created
General Flow|1. On sign in screen, choose Sign Up<br>2. Enter User name<br>3. If User name is taken, show “This user already exist”<br>4. If not show “This user is available”<br>5. Finish Signing Up
Exceptions| Username already taken
Tests| Can the app save user's’ profile and show it when users are trying sign up


## Mood History
## Use case 11 - US 04.01.01
#### As a participant, I want to view as a list my mood history, sorted by date and time, in reverse chronological order (most recent coming first).

Requirements| Content
---|---
Use Case Name| ViewMoodList
Participants(s)| participant
Goal| the participant can choose to view a list of post mood updates sorted in reverse chronological order.
Trigger| users goes to mood history
Precondition| at least one mood exists
Postcondition| past moods are displayed in a list
General Flow|1. Choose the User Profile<br>2. Mood history is shown in sorted order
Exceptions| No mood events exist
Tests| Can the app shows previous mood as a list in reverse chronological order.


## Use case 12 - US 04.02.01
As a participant, I want to filter my mood history list to show only mood events that occurred in the most recent week.

Requirements| Content
---|---
Use Case Name| filterMoodList
Participants(s)| participant
Goal| change display of mood list such that it only shows mood events in a certain time frame
Trigger| user views mood list and chooses to filter the results
Precondition| the users knows by which filter they want to sort the mood list
Postcondition| the displayed mood list is changed to show only moods in a certain time frame
General Flow|1. Participant goes to view their mood history<br>2. Participant hits the filter button<br>3. Participant chooses time frames from a pop-up wheel<br>4. Participant his search button
Exceptions| No mood events exist
Tests| Does the app shows most recent week’s mood event when users filter the mood history?


## Use case 13 - US 04.03.01
#### As a participant, I want to filter my mood history list to show only mood events with a particular emotional state.

Requirements| Content
---|---
Use Case Name| filterMoodList
Participants(s)| participant
Goal| filter the list such that only moods if a certain emotional state are displayed
Trigger| user views mood history and chooses to filter result by emotional state
Precondition| user knows what emotional state they wish to search by
Postcondition| mood list displays only moods with a particular emotional state
General Flow|1. Go to their mood history<br>2. Choose Filter<br>3. Choose emotional state<br>4. A list of Mood is shown with the state
Exceptions| No mood event exists
Tests| Can the users filter their moods with specific emotional states?

## Use case 14 - US 04.04.01
#### As a participant, I want to filter my mood history list to show only mood events whose reason why text contains a given word.

Requirements| Content
---|---
Use Case Name| filterMoodList
Participants(s)| participant
Goal| change displayed mood history list such that only moods with reasons that contain certain text are displayed
Trigger| user views mood history and chooses to sort by a given word
Precondition| user knows which word they wish to filter by
Postcondition| displayed mood list is changed such that only moods that gave reasons containing the search text are shown.
General Flow|1. Go to their mood history<br>2. Choose filter<br>3. Enter words to find in Reason text box<br>4. Choose Search
Exceptions| No mood event exists
Tests| Does the filtered mood list contain the correct mood events?

## Mood Following and Sharing
## Use case 15 - US 05.01.01
#### As a participant, I want to ask another participant to follow their most recent mood event.

Requirements| Content
---|---
Use Case Name| askPermission
Participants(s)| participant
Goal| To ask another user to follow their most recent mood event
Trigger| Participant searches for user and requests to follow
Precondition| User exists for participant to follow
Postcondition| Participant successfully follows another user
General Flow|1. Participant chooses another user to follow<br>2. Partivipant makes request to other user<br>3. Participant is allowed to view the other users moods if granted permission.
Exceptions| Participant is already following the user
Tests| Did the other participant receive a follow request?


## Use case 16 - US 05.02.01
#### As a participant, I want to grant another participant permission to follow my most recent mood event.

Requirements| Content
---|---
Use Case Name| grantPermission
Participants(s)| Participant
Goal| To grant another participant permission to follow most recent mood event
Trigger| 
Precondition| Another participant asks for permission 
Postcondition| Participant can now follow your mood event
General Flow| 1. Notification or pop up to tell participant that another user wants permission for a particular mood event<br>2. Participant can choose to allow the participant to follow<br>3. Requesting participant is notified if they have permission or not.
Exceptions| 
Tests| Upon granting permission, is the other participant able to follow the current participants mood event?

## Use case 17 - US 05.03.01
#### As a participant, I want to view as a list the most recent mood events of the participants I am granted to follow, sorted by date and time, in reverse chronological order (most recent coming first).

Requirements| Content
---|---
Use Case Name| recentFollowedSorted
Participants(s)| Participant
Goal| To view a list of most recent mood events of the participants that they are following, sorted by date and time, in reverse chronological order
Trigger| Default behavior when viewing moods
Precondition| There are moods to view
Postcondition| Participant can now view a list of mod recent mood events of the participants that they are following, sorted by date and time, in reverse chronological order.
General Flow|1. Participant clicks the filter button<br>2. List is filtered by the requested parameters
Exceptions| No followed participants
Tests| Does the filtered mood list contain the correct mood events?

## Use case 18 - US 05.04.01
### As a participant, I want to filter my mood following list to show only mood events that occurred in the most recent week.

Requirements| Content
---|---
Use Case Name| recentWeekList
Participants(s)| Participant
Goal| To filter mood list to show moods that happened in the most recent week
Trigger| Participant chooses to filter moods
Precondition| Participant has a list of moods 
Postcondition| List of moods are now filtered by those that happened in the most recent week
General Flow|1. Participant clicks the filter button<br>2. List is filtered by the requested parameters
Exceptions| No mood events exist
Tests| Does the filtered mood list contain the correct mood events?

## Use case 19 - US 05.05.01
### As a participant, I want to filter my mood following list to show only mood events with a particular emotional state.

Requirements| Content
---|---
Use Case Name| filterFollowByEmotion
Participants(s)| participant
Goal| To filter moods by a particular emotional state
Trigger| Choose Filter and search
Precondition| There is a following list
Postcondition| List of moods are now filtered by that particular emotional state
General Flow| 1. Choose filter<br>2. Choose The emotional state<br>3. Search
Exceptions| No mood events exist
Tests| Does the filtered mood list contain the correct mood events?

## Use case 20 - US 05.06.01
### As a participant, I want to filter my mood following list to show only mood events whose reason why text contains a given word.

Requirements| Content
---|---
Use Case Name| filterFollowByReason
Participants(s)| Participant
Goal| User filters mood list to show matches from a certain word
Trigger| Choose Filter, enter reason and search
Precondition| Following list exist
Postcondition| A list that satisfy the search is returned
General Flow|1. Choose Filter<br>2. Enter word to search in reason text box<br>3. Search
Exceptions| No mood events exist
Tests| Does the filtered mood list contain the correct mood events?

## Geolocation and Maps

## Use case 21 - US 06.01.01

### As a participant, I want to optionally attach my current location to a mood event.

Requirements| Content
---|---
Use Case Name| addLocation
Participants(s)| participant
Goal| Add user’s current location attached to mood event
Trigger| User selects option to attach current location
Precondition| Mood event exists and have access to user's current location
Postcondition| Current location attached to mood condition
General Flow|1. Choose Add Mood<br>2. Choose Location<br>3. Post the Mood
Exceptions| Location cannot be found (GPS?)
Tests|Is the location the participants current location?


## Use case 22 - US 06.02.01
### As a participant, I want to see a map of the mood events (showing their emotional states) from my filtered mood history list (that have locations).

Requirements| Content
---|---
Use Case Name| seeMapHistory
Participants(s)| participant
Goal| To see a map that contains mood events, in the user’s mood history list, based on their location
Trigger| User opens map and chooses to show moods from mood history list
Precondition| User has moods with geolocation
Postcondition| Map containing mood events from mood history list at their respective locations are shown
General Flow|1. Choose Map<br>2. Choose ‘my history’ option<br>3. Map is shown with mood events from mood history list
Exceptions| No mood events exist with mapping
Tests| Does the map contain all mood events from the filtered mood history list?<br>Does the map contain mood events not from the filtered mood history list?

## Use case 23 - US 06.03.01
### As a participant, I want to see a map of the mood events (showing their emotional states and the username) from my filtered mood following list (that have locations).

Requirements| Content
---|---
Use Case Name| SeeMapFollowing
Participants(s)| participant
Goal| To show a map that contains mood events, in the user’s mood following list, based on their location
Trigger| User opens maps and chooses to show moods from mood following list
Precondition| Want to see the map of Mood
Postcondition| Map containing mood events from mood following list at their respective locations are shown
General Flow| 1. Choose Map<br>2. Choose ‘following’ option<br>3. Map is shown with mood event from following list
Exceptions| No mood events exist with mapping
Tests| Does the map contain all mood events from the filtered mood following list?<br>Doe the map contain mood events not from the filtered mood following list?


## Use case 24 - US 06.04.01

### As a participant, I want to see a map of the most recent mood event of every participant (showing their emotional states) if the event has a location and is within 5 km of my current location.

Requirements| Content
---|---
Use Case Name|  showMoodByMap
Participants(s)| participant
Goal| Show Mood event that is recently posted and within 5km of current location by their posters (and their emotional state if available) on map
Trigger| Add location distance as a filter
Precondition| There are moods to filter
Postcondition| Map is shown with Moods satisfy the requirements
General Flow|1. Choose filter<br>2. Set furthest distance of moods to show<br>3. Map is shown with mood event recently added within filtered distance
Exceptions| No mood events exist with mapping
Tests| Do the mood events have a location?<br>Is the location 5km of our current location?

## Offline Behavior

## Use case 25 - US 07.01.01

### As a participant, I want to add, edit, or delete a mood event while offline, and have any of these changes synchronized once I get connectivity.

Requirements| Content
---|---
Use Case Name| UseOffline
Participants(s)| participant
Goal| Modification made to mood event offline will be sent online when connected to internet
Trigger| Obtained connection to internet
Precondition| Modified mood event offline
Postcondition| Modification synchronized
General Flow| 1. User makes changes offline<br>2. User connects to internet<br>3. Changes synchronized
Exceptions| ElasticSearch cannot save<br>ElasticSearch cannot load
Tests| When online, were the changes synchronized?

