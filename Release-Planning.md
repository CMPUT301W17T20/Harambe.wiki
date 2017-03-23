## Project Plan:
### By part 3 (27th Feb):
* Design key attributes and methods for classes - 22th Feb ✓
* UML class diagrams - 22th Feb ✓
* Create unit tests - 24th Feb ✓

### By part 4 (March 13th):
* Adding, viewing, editing, and deleting mood (includes adding reasons and emoticons) -  3rd Mar ✓
* Social Tab Framework - 3rd Mar ✓
* Create and get all Controllers working - 3rd Mar ✓
* Update Mood and User Adapters - 3rd ✓
* Find Emoticons - 3rd ✓
* Update Unit Tests - 10 Mar ✓
* Get moods working with Elastic Search - 10th Mar ✓
* Working Login Screen - 10th Mar ✓
* Create Intent tests - 10th Mar     # Unexpected Issue Encountered #
* Users on Elastic Search - 10th Mar ✓
* Update UML and Storyboard - 10 Mar ✓


### By part 5 (April 3rd):
* Profile creation - 17th Mar ✓
* Filters for Moods - 17th Mar 
* Background colours - 17th Mar ✓
* Display map containing moods from mood history - 17th Mar
* Get Users working for Elastic Search - 17th Mar 
* Social Tab Full Functionality - 17th Mar 
* Fully implement follower list - 17th Mar 
* Mood commenting - 24th Mar 
* Make sure follower list works with map - 24th Mar
* Final UML update - 2nd April
* Bug fixing - 2nd April

## Wow Factor/ Extra Functionality:
* Commenting on other users moods
* User privacy
* User Blocking (MAYBE)

## **Use cases to be done by project part 4**

Build fragment framework and all UI/navigation elements along with loading and uploading data online

**Moods**

US 01.01.01 AddMood

> The user can add moods to their mood history

US 01.02.01 IncludeEmote

> Include emotional states

US 01.03.01 SimilarEmote

> An Emotional state stay identical in every view

US 01.04.01 ViewMoodDetails

> The participant can view mood details

US 01.05.01 EditMoodDetails

> The participant can edit mood details

US 01.06.01 DeleteMoodDetails

> The participant can delete mood events

US 02.01.01 AddTextReason

> The participant can add a textual reason for their mood

US 02.04.01 AddSocialSituation 

> The participant can add a social situation as the reason for their mood

**Mood History**

US 04.01.01 ViewMoodList

> The participant can choose to view a list of their post mood updates sorted in reverse chronological order.

**Profile**

US 05.03.01 recentFollowedSorted

> The participant can choose to view a list of post mood updates of followed users sorted in reverse chronological order.

## **Use cases to be done by project part 5:**

Finish temp functions of part 4 and fully implement maps and comment system

**Moods**

US 02.02.01 and US 02.03.01 AddPhotographReason 

> The participant can add a picture as the reason for their mood (<65536 bytes)

**Mood History**

US 04.02.01 and US 04.03.01 and US 04.04.01 filterMoodList

> Change display of mood list such that it only shows mood events in a certain time frame

**Offline Behavior**

US 07.01.01 UseOffline

> Modification made to mood event offline will be sent online when connected to internet

**Profile**

US 03.01.01 CreateProfile

> The user can create a profile

**Mood Following and Sharing**

US 05.01.01 askPermission

> The user can ask another user to follow their most recent mood event trigger

US 05.02.01 grantPermission

> The user grants permission to follow most recent mood trigger to other user

US 05.04.01 recentWeekList

> Filter followed list to show only moods that happened in the most recent week

US 05.05.01 filterFollowByEmo

> Filter followed list to show only moods of a chosen emotion

US 05.06.01 filterFollowByReason

> Filter followed list to show only moods with reasons containing search text

**Geolocation and Maps**

US 06.01.01 addLocation

> Add user’s current location attached to mood event

US 06.02.01 seeMapHistory

> To see a map that contains mood events, in the user’s mood history list, based on their location

US 06.03.01 SeeMapFollowing

> Show a map that contains mood events, in the user's mood following list, based on their location

US 06.04.01 showMoodByMap

> Show mood event that is recently posted and within 5km of current location by their posters on map

