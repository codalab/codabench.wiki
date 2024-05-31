**August 2023:** This page is outdated and will be updated soon.

---

# Overview
The competition detail page is the main way to interact with competitions. This is where your participants (Or if you are a participant) will read the pages you uploaded, register, make submissions, and check results.

<img width="1250" alt="codabench-overview-doc" src="https://github.com/codalab/codabench/assets/11784999/f6816bd8-af4e-4ab0-99b3-61a69d7e1278">

1) Editor (organizer feature)
1) Copy competition secret url (Document icon, secret url covered)
1) Competition Detail Tab Navigation
   - Get Started
   - Phases
   - My Submissions
   - Results
   - Forum (if enabled)
1) Competition Detail Tab Pane Navigation

## Competition organizer features

This features are only for competition organizers.

<img width="942" alt="codabench-doc-2" src="https://github.com/codalab/codabench/assets/11784999/49ca5f21-a10f-4453-a04e-4ac30bfa27b2">

- Editor
- Manage participants
- Manage submissions
- Manage dumps (save the current state of the competition as a bundle)
- Migration

### Manage Competition
![image](https://user-images.githubusercontent.com/28552312/71231344-5c7d8e00-22a2-11ea-879e-6b2ceb6d403f.png)

- Edit Competition: Takes you to the edit form for the competition
- Draft/Published: Button used to publish/unpublish your competition that shows the current state. (Draft being unpublished)
- Create Competition Dump: Creates a competition dump from the current competition state. The file will appear in the same modal once it's done.
- Refresh Table: Refreshes the current files, for example any competition dumps that have just finished.

# Overview

## Organizer Admin Features

### Submissions
To access these features, simply visit the competition detail page, click the admin access icon, and select manage submissions. From here you can:
 - Delete submissions
 - Re-run submissions
 - Set a submissions score
 - Force a submission to leaderboard

You can also view the logs, and all output associated with a submission.

#### Manage Submissions
![image](https://user-images.githubusercontent.com/28552312/71231464-f04f5a00-22a2-11ea-9ee6-a9280c97e220.png)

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
To access these functions, simply visit the participants page. From here you should be able to:
 - Email all participants
 - Approve/Deny participants
 - Revoke participants

#### Manage Participants
![image](https://user-images.githubusercontent.com/28552312/71231630-aa46c600-22a3-11ea-8efd-2390914de2e8.png)

- Search: Search for a participant by username or email address.
- Status: Filter participants by status
- Email Participants: Opens a modal to email all participants:
   - Subject: The email subject
   - Content: The email content
![image](https://user-images.githubusercontent.com/28552312/71231782-26410e00-22a4-11ea-8023-fba2e9aab6a0.png)

## Copy Competition Secret URL:
Clicking the document icon copies the competition secret URL to your clipboard.

## Competition Detail Tab Navigation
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
![image](https://user-images.githubusercontent.com/28552312/71232130-8dab8d80-22a5-11ea-8474-cd89dfcb6b5c.png)

## Competition Detail Tab Pane Navigation (Only on Get Started Tab)
These links are used to navigate between the default and user created pages for the competition.