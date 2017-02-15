Uses Cases:

US 01.01.01
As a participant, I want to add a mood event to my mood history, each event with the current date and time, a required emotional state, optional trigger, and optional social situation.
Use Case Name AddMood
Participants(s): participant
Goal: The user can add moods to their mood history
Trigger: user chooses to add a mood
Precondition: participant registered for an account
Postcondition: User successfully adds a mood that is visible in their mood history
General Flow:
Choose Add Mood
Enter Details
Save and return
Exceptions:
Tests: 


US 01.02.01
As a participant, I want the emotional states to include at least: anger, confusion, disgust, fear, happiness, sadness, shame, and surprise.  
Use Case name: IncludeEmote
Participants(s): participant
Goal: include emotional states
Trigger: user include emotional states when adding Mood
Precondition: user adding mood
Postcondition: emotional state added to Mood
General Flow: 
Choose add Mood
Choose add Emo state
Choose Emo state
Post Mood
Exceptions: 
Tests:


US 01.03.01
As a participant, I want consistent emoticons and colors to depict and distinguish the emotional states in any view.
Use case name: SimilarEmote
Participants(s): participant
Goal: an Emo state stay identical in every view
Trigger: switch view
Precondition: Emo state exists
Postcondition: After switching views, the emo state doesn’t change
General Flow:
View some Mood with Emo state
Switch view
Emo state remain unchanged
Exceptions:
Tests:


US 01.04.01
As a participant, I want to view a given mood event and all its available details.
Use Case name: ViewMoodDetails
Participants(s): participant
Goal: the participant can view mood details
Trigger: the participant selects a mood event in their mood history
Precondition: the mood event exists
Postcondition: a mood’s details is shown
General Flow:
Choose a Mood
Show details of that Mood
Exceptions:
Tests:


US 01.05.01
As a participant, I want to edit the details of a given mood event of mine.
Use Case name: EditMoodDetails
Participants(s): participant
Goal: the participant can edit mood details
Trigger: the participant selects a mood event in their mood history and chooses to edit
Precondition: the mood event exists
Postcondition: the mood is edited with new details
General Flow:
Choose a Mood that belong to that participant
Show details of that Mood
Choose the option to modify the Mood
Save and return
Exceptions:
Tests:

US 01.06.01
As a participant, I want to delete a given mood event of mine.
Use Case name: DeleteMoodDetails
Participants(s): participant
Goal: the participant can delete mood events
Trigger: the participant selects a mood event in their mood history and chooses to delete
Precondition: the mood event exists
Postcondition: the mood event is deleted
General Flow:
Choose a Mood that is the participant's
Show detail of the mood
Choose delete
Return
Exceptions:
Tests:

US 02.01.01
As a participant, I want to express the reason why for a mood event using a brief textual explanation (no more than 20 characters or 3 words).
Use case name: AddTextReason
Participants(s): participant
Goal: the participant can add a textual reason for their mood
Trigger: participant edits their mood and chooses to add a textual reason
Precondition: the mood event exists
Postcondition: a textual reason for the mood is added
General Flow:
Choose Add Mood
Enter reasons in text box
Save and return
Exceptions:
Tests:

US 02.02.01 and US 02.03.01
As a participant, I want to express the reason why for a mood event using a photograph.
As a system administrator, I want the storage for each photographic image to be under 65536 bytes.

Use case name: AddPhotographReason 
Participants(s): participant
Goal: the participant can add a picture as the reason for their mood
Trigger: participant edits their mood and chooses to add a photographic reason
Precondition: the mood event exists
Postcondition: a photographic reason for the mood is added
General Flow:
Choose Add Mood
Choose Add picture
Pick Picture
Save and return
Exceptions: image is not under 65536 bytes
Tests:

Under exceptions for US 02.02.01

US 02.04.01
As a participant, I want to specify the social situation for a mood event to be one of: alone, with one other person, with two to several people, or with a crowd.
Use case name: AddSocialSituation 
Participants(s): participant
Goal: the participant can add a picture as the reason for their mood
Trigger: participant edits their mood and chooses to add a social situation for their mood
Precondition: the mood event exists
Postcondition: a social situation for the mood is added
General Flow:
Choose add Mood
Choose social situation
Choose a situation
Save and return
Exceptions:
Tests:

Profile
US 03.01.01
As a user, I want a profile with a unique username.
Use case name: CreateProfile
Participants(s): participant
Goal: the participant can create a profile
Trigger: participant chooses create a profile from the main screen
Precondition: the chosen username is unique
Postcondition: a profile is created
General Flow:
On sign in screen, choose Sign Up
Enter User name
If User name is taken, show “This user already exist”
If not show “This user is available”
Finish Signing Up
Exceptions:
Tests:


Mood History
US 04.01.01
As a participant, I want to view as a list my mood history, sorted by date and time, in reverse chronological order (most recent coming first).
Use case name: ViewMoodList
Participants(s): participant
Goal: the participant can choose to view a list of post mood updates sorted in reverse chronological order.
Trigger: users goes to mood history
Precondition: at least one mood exists
Postcondition: past moods are displayed in a list
General Flow:
Choose the User Profile
Mood history is shown in sorted order
Exceptions:
Tests:

Glossary and Information Sources