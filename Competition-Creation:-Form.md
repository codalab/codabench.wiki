# Overview:
Competitions can now be created through a wizard/form. This page will cover each different tab of the competition form correlating to a section, and the fields for each section.


## Details:
The details tab covers all basic competition info, such as title, logo, description, and the queue used.

![image](https://user-images.githubusercontent.com/28552312/70936146-962a6c80-1ff6-11ea-9725-815d8bf04870.png)

- Title: The title of your competition.
- Logo: The logo corresponding to your competition
- Description: The description of your competition
- Queue: If you've previously created a queue through queue management, you can assign your competition to use it here.


## Participation:
The participation tab covers your terms and conditions for the competition, and settings for auto-approval of participants.

![image](https://user-images.githubusercontent.com/28552312/70936536-57e17d00-1ff7-11ea-893b-c056fa225223.png)

- Terms: Your terms and conditions for the competition.
- Auto Approve Registration: If checked, the organizer is not required to approve new participants.


## Pages:
In the pages section, you can add any additional content you would like to display to competition participants as `pages`. (Tabs on the competition detail page).

![image](https://user-images.githubusercontent.com/28552312/70936678-a8f17100-1ff7-11ea-8753-fb93dcb6fa7e.png)

Clicking add page should present you a modal with the following layout:
![image](https://user-images.githubusercontent.com/28552312/70936761-d76f4c00-1ff7-11ea-86e7-ffa0d8b48a08.png)

- Title: The title of the page you are adding
- Content: The content of your page formatted as Markdown.

## Phases:
The phases section allows you to define your phases and their attached tasks.

![image](https://user-images.githubusercontent.com/28552312/70937064-8ca20400-1ff8-11ea-8820-460c9cd88d5e.png)

By clicking add phase, you should be presented with a modal for phase creation:
![image](https://user-images.githubusercontent.com/28552312/70937347-f91d0300-1ff8-11ea-850a-a1d92609ea40.png)

- Name: The name of your phase
- Start: The start day of your phase
- End: The end day of your phase
- Tasks: Here you can assign one or multiple task objects to your phase. Tasks are problems that the submission should be solving. For more information, see the explanation on competition structure here: If you don't have any tasks created yet, click the green button at the bottom of the new phase modal titled `Manage Tasks/Datasets`
- Description: The description for your phase

*Advanced*
- Execution Time Limit: The time limit for submission execution time measured in seconds (Currently the label says this is measured in MS but this seems to be false)
- Max submissions per day: The max submissions allowed for the phase. The time period is from midnight UTC to midnight the next day UTC.
- Max submissions per person: The absolute max amount of submissions a participant can make to this phase.