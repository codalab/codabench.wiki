# The wiki has moved ! 
# This wiki is no longer maintained. Please go to the new link for an updated wiki : [https://docs.codabench.org](https://docs.codabench.org)


- [The wiki has moved !](#the-wiki-has-moved-)
- [This wiki is no longer maintained. Please go to the new link for an updated wiki : https://docs.codabench.org](#this-wiki-is-no-longer-maintained-please-go-to-the-new-link-for-an-updated-wiki--wikicodabenchorg)
- [Overview](#overview)
- [Competition organizer features](#competition-organizer-features)
    - [Submissions](#submissions)
    - [Participants](#participants)
    - [Copy competition secret URL](#copy-competition-secret-url)
- [Competition Detail Tab Navigation](#competition-detail-tab-navigation)
    - [Get Started](#get-started)
    - [Phases](#phases)
    - [My Submissions](#my-submissions)
    - [Results](#results)

# Overview
The competition detail page is the main way to interact with competitions. This is where your participants (Or if you are a participant) will read the pages you uploaded, register, make submissions, and check results.

<img width="1250" alt="codabench-overview-doc" src="https://github.com/codalab/codabench/assets/11784999/f6816bd8-af4e-4ab0-99b3-61a69d7e1278">

1) Editor (organizer feature)
1) Copy competition secret URL (Document icon, secret URL covered)
1) Competition Detail Tab Navigation
   - Get Started
   - Phases
   - My Submissions
   - Results
   - Forum (if enabled)
1) Competition Detail Tab Pane Navigation


# Competition organizer features

These features are only for competition organizers.

<img width="942" alt="codabench-doc-2" src="https://github.com/codalab/codabench/assets/11784999/49ca5f21-a10f-4453-a04e-4ac30bfa27b2">

- Editor
- Manage participants
- Manage submissions
- Manage dumps (save the current state of the competition as a bundle)
- Migration



### Submissions

From here, you can:
 - Delete submissions
 - Re-run submissions
 - Set a submissions score
 - Force a submission to leaderboard

You can also view the logs, and all output associated with a submission.

<img width="1056" alt="submissions" src="https://github.com/codalab/codabench/assets/11784999/e42ea472-4f52-4f0e-8dfb-a39cba8b3838">

- Download CSV: Download a CSV file with all submission info
- Re-run all submissions per phase: Re-runs all submissions in a phase.
- Search: Used to search for a submission by file name
- Phase: Used to filter submissions by phase
- Status: Used to filter submissions by status
- Action Buttons:
   - Blue Circular Arrow: Re-runs the submission
   - Yellow Cross: Cancels the current submission if it is running
   - Red Trash Can: Deletes the submission
   - Green arrow: Puts this submission on the leaderboard

### Participants

From here, you should be able to:
 - Email all participants
 - Approve/Deny participants
 - Revoke participants

<img width="892" alt="participants" src="https://github.com/codalab/codabench/assets/11784999/4f331c80-7d24-47f7-ba4f-71d4bd9dc003">


- Search: Search for a participant by username or email address.
- Status: Filter participants by status
- Email Participants: Opens a modal to email all participants:
   - Subject: The email subject
   - Content: The email content

<img width="882" alt="email" src="https://github.com/codalab/codabench/assets/11784999/d369cbf6-a129-4599-ae39-defe99b8aaac">


### Copy competition secret URL
Clicking the document icon copies the competition secret URL to your clipboard.


# Competition Detail Tab Navigation
Used to navigate between the different sections of the competition detail page.

### Get Started
Contains all the organizer made pages, and some defaults.

![image](https://user-images.githubusercontent.com/28552312/71232172-b5025a80-22a5-11ea-8b9f-0a5a85499382.png)

### Phases
Contains a diagram list with details on each phase in the order in which they're active.

![image](https://user-images.githubusercontent.com/28552312/71232052-3c030300-22a5-11ea-9718-76cd7f6d5a37.png)

### My Submissions
This view contains a table with all your submissions, and allows you to upload new ones.

![image](https://user-images.githubusercontent.com/28552312/71232079-54731d80-22a5-11ea-9190-17dc7505535e.png)

### Results
This view contains the leaderboard results.

<img width="1183" alt="leaderboard" src="https://github.com/codalab/codabench/assets/11784999/ebf6b2b9-41f0-419f-9c95-cf0f4d8a5ffc">
