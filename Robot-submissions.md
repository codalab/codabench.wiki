# The wiki has moved ! 
# This wiki is no longer maintained. Please go to the new link for an updated wiki : [https://docs.codabench.org](https://docs.codabench.org)


- [The wiki has moved !](#the-wiki-has-moved-)
- [This wiki is no longer maintained. Please go to the new link for an updated wiki : https://docs.codabench.org](#this-wiki-is-no-longer-maintained-please-go-to-the-new-link-for-an-updated-wiki--wikicodabenchorg)
- [Overview](#overview)
- [Pre-requisite](#pre-requisite)
- [Getting started](#getting-started)
  - [Upload a bundle](#upload-a-bundle)
  - [Set the competition to allow robot submissions](#set-the-competition-to-allow-robot-submissions)
  - [Set yourself to Is bot](#set-yourself-to-is-bot)
  - [Change CODALAB\_URL address](#change-codalab_url-address)
  - [Choose the competition](#choose-the-competition)
  - [Making submission](#making-submission)
  - [View submission details](#view-submission-details)
  - [Finally](#finally)
- [Using the Scripts:](#using-the-scripts)
  - [Setup:](#setup)
  - [get\_competition\_details.py:](#get_competition_detailspy)
  - [example\_submission.py:](#example_submissionpy)
  - [get\_submission\_details.py](#get_submission_detailspy)
  - [rerun\_submission.py](#rerun_submissionpy)
      - [Running the script](#running-the-script)

This script is designed to test the Robot Submissions feature. Robot users should be able to submit to bot-enabled competitions without being admitted as a participant.

# Overview
This article will explain how to make a robot submission on your local computer, and how to present the results on the Leaderboard.

# Pre-requisite
- python3
- demo bundle: autowsl
- Github download URL: https://github.com/codalab/competitions-v2/tree/codabench/sample_bundle/src/tests/functional/test_files/AutoWSL_sample
![demo bundle](https://user-images.githubusercontent.com/50364579/102425038-7d102d80-4047-11eb-9d67-4590426e91f0.png)
- download robot submission sample script here: [link](https://github.com/codalab/competitions-v2/tree/develop/docs/example_scripts)

Brief description for demo bundle
- `code_submission`: It contains the sample bundle for the code submission and the code solution for the submission.
 - `auto_wsl_code_submission.zip`:This bundle is used for making submission.
 - `new_v18_code_mul_mul.zip`： The bundle is multiple phases, each phase has multiple tasks, and between these tasks, they share the same scoring program, that is, there is no need to copy multiple scoring program for hardcode.
 - `new_v18_code_mul_mul_sep_scoring.zip`： This bundle is multiple phases, multiple tasks under each phase share a scoring program that is exclusive to their particular phase.
 - `new_v18_code_sin_mul.zip`: This is the sample bundle of a single phase multi-task that shares the same scoring program.
![image](https://user-images.githubusercontent.com/50364579/102425514-73d39080-4048-11eb-8689-c21d6d1ae4ac.png)

- `dataset_submission`: It contains the sample bundle for data submission and the corresponding dataset solution for submission.
 - `AutoWSL_dataset_submission.zip`： This is the bundle used for dataset submissions.
 - `new_v18_dataset_mul_mul.zip`:This is a multi-phase, each phase has multiple tasks below the sample bundle, multiple tasks, using the same scoring program, do not need to copy multiple scoring program for hardcode
 - `new_v18_dataset_mul_mul_sep_scoring.zip`： This is a multi-phase, each phase has multiple tasks below the sample bundle, the task between the different phases, using a different scoring program, that is, each phase has its own independent scoring program.
 - `new_v18_dataset_sin_mul.zip`： This is a sample bundle of single-phase multi-task commit datasets.
![image](https://user-images.githubusercontent.com/50364579/102425665-b72dff00-4048-11eb-9b65-caa05e2f409d.png)

# Getting started

## Upload a bundle
Use the sample bundle provided above to upload the bundle and create a competition
![image](https://user-images.githubusercontent.com/50364579/102425747-e8a6ca80-4048-11eb-9d2d-09a59f63df09.png)

## Set the competition to allow robot submissions
On the created competition page, click the EDIT button

![image](https://user-images.githubusercontent.com/50364579/102425807-08d68980-4049-11eb-96ef-2220a7a70bda.png)

Then click on the Participation tab, then scroll down to the bottom and click on Allow robot submission and click SAVE button.

![image](https://user-images.githubusercontent.com/50364579/102425846-20157700-4049-11eb-93ed-e38e4db91611.png)
![image](https://user-images.githubusercontent.com/50364579/102425904-43d8bd00-4049-11eb-86c2-870d743baa00.png)

After the above steps are done, the Competition is allowed for making robot submission.

## Set yourself to Is bot
[link](https://www.codabench.org/admin/)
Go to the backend administration page, PROFILES tab bar below the user

![image](https://user-images.githubusercontent.com/50364579/102426012-7b476980-4049-11eb-96f9-f88d716ed4ea.png)
![image](https://user-images.githubusercontent.com/50364579/102426040-8a2e1c00-4049-11eb-9477-3b1b128ef0ef.png)

Check the `is bot` box, click save. You can now proceed with your robot submissions.

## Change CODALAB_URL address
Change CODALAB_URL address in following scripts:`get_competition_details.py`, `example_submission.py`, `get_submission_details.py`
CODALAB_URL = 'https://www.codabench.org/'

> Find scripts at `docs/example_scripts`

## Choose the competition
Run the following command on the command line: `python3 get_competition_details.py`
What you're about to see is something like this
![image](https://user-images.githubusercontent.com/50364579/102426221-e5600e80-4049-11eb-95ed-3abf37ffd1d5.png)

Choose the ID of the competition you are interested in, for example 127.
![image](https://user-images.githubusercontent.com/50364579/102426259-f6a91b00-4049-11eb-8e73-54bcd0514099.png)

Run the script again with the competition ID as a parameter
`python3 get_competition_details.py 127`
Then you will see the following
![image](https://user-images.githubusercontent.com/50364579/102426306-0c1e4500-404a-11eb-8e0a-a056cd9ffdab.png)

You can select the phase ID you're interested in, then use it as the second argument and run the script again, this time you'll get the task information associated with that phase.
`python3 get_competition_details.py 127 215`
![image](https://user-images.githubusercontent.com/50364579/102426338-1f311500-404a-11eb-9a85-42cfa7b4f34c.png)

## Making submission
Inside the `example_submission.py` script, configure these options:
![image](https://user-images.githubusercontent.com/50364579/102426374-340da880-404a-11eb-8bf0-e62498560c38.png)

- `CODALAB_URL` can be changed if not testing locally.
- `USERNAME` and `PASSWORD` should correspond with the user being tested.
- `PHASE_ID` should correspond with the phase being tested on.
- `TASK_LIST` can be used to submit to specific tasks on a phase. If left blank, the submission will run on all tasks.
- `SUBMISSION_ZIP_PATH` You can fill in the absolute path of the submission directly.

The idea here is that I'm going to test all the tasks below the competition with phase ID `215`.
Then run the script.
`python3 example_submission.py`
![image](https://user-images.githubusercontent.com/50364579/102426590-91095e80-404a-11eb-9b13-3b04b6d7c05d.png)

You can see that you have successfully submitted the submission bundle.

## View submission details
Configure the` get_submission_details.py` options before running.
![image](https://user-images.githubusercontent.com/50364579/102426640-a9797900-404a-11eb-9d28-12fe9b6e9544.png)

- `CODALAB_URL` can be changed if not testing locally.
- `USERNAME` and `PASSWORD` should correspond with the user being tested.
Run the `get_submission_details`.py script with the ID of the phase containing the desired submission as the first argument.

Since we chose `215` for our phase ID above, we'll choose `215` here.

Then run the script.
`python3 get_submission_details.py 215`
![image](https://user-images.githubusercontent.com/50364579/102426710-d29a0980-404a-11eb-9ec7-cb9c1d5cb732.png)

Find the ID of the desired submission. For example, `542`.

Then run the script.
`python3 get_submission_details.py 215 542`
![image](https://user-images.githubusercontent.com/50364579/102426762-e7769d00-404a-11eb-9f11-9df1039225a2.png)

## Finally
Finally, you can go to the competition page, add your submission, and add it to the Leaderboard!
![image](https://user-images.githubusercontent.com/50364579/102426802-007f4e00-404b-11eb-88c2-305bcb789a5c.png)

On the Leaderboard, you can see the score details of each of your tasks.
![image](https://user-images.githubusercontent.com/50364579/102426823-0d9c3d00-404b-11eb-8068-d8fe454dcec2.png)


# Using the Scripts:

## Setup:

* Create a competition with robot submissions enabled

  [Example competition bundle](https://github.com/codalab/competitions-v2/blob/develop/src/tests/functional/test_files/competition.zip)


![Edit Competition Page Allow Bots Checkbox](https://user-images.githubusercontent.com/39388873/87486437-3037af00-c5f0-11ea-8edf-e758c969ab84.jpeg)

* Create a user and enable the bot user flag on the Django admin page.

![Admin Page Is Bot Checkbox](https://user-images.githubusercontent.com/39388873/87486786-e9968480-c5f0-11ea-997f-b3a875f7f7d1.jpeg)

---

## get_competition_details.py:

* Inside the [`get_competition_details.py`](https://github.com/codalab/competitions-v2/blob/develop/docs/example_scripts/get_competition_details.py) script, configure these options:

![image](https://user-images.githubusercontent.com/39388873/89593505-32aeb280-d804-11ea-9262-7594958f1cfe.png)

* `CODALAB_URL` can be changed if not testing locally.

* Run the `get_competition_details` script with no arguments.

* Find the competition you want to test on.

* Run the `get_competition_details` script again with the competition ID as the only argument.

* Find the phase you want to test on.

* If you want to use the task selection feature, run the script again with the competition ID as the first argument and the phase ID as the second argument.

* Select the task you would like to run your submission on.

* Use the phase ID and task IDs to configure `example_submission.py`.

---

## example_submission.py:

* Inside the [`example_submission.py`](https://github.com/codalab/competitions-v2/blob/develop/docs/example_scripts/example_submission.py) script, configure these options:

![Submission Example Options](https://user-images.githubusercontent.com/39388873/89591433-03497700-d7ff-11ea-8016-517408ba4a4a.png)

* `CODALAB_URL` can be changed if not testing locally.

* `USERNAME` and `PASSWORD` should correspond with the user being tested.

* `PHASE_ID` should correspond with the phase being tested on.

* `TASK_LIST` can be used to submit to specific tasks on a phase. If left blank, the submission will run on all tasks.

* `SUBMISSION_ZIP_PATH` should be changed if testing on anything but the default "Classify Wheat Seeds" competition. An example submission can be found [here](https://github.com/codalab/competitions-v2/blob/develop/src/tests/functional/test_files/submission.zip).

* Run this script in a python3 environment with `requests` library installed.

---

## get_submission_details.py

* Configure the [`get_submission_details.py`](https://github.com/codalab/competitions-v2/blob/develop/docs/example_scripts/get_submission_details.py) options before running.

![Submission Details Options](https://user-images.githubusercontent.com/39388873/89593680-a0f37500-d804-11ea-9bc0-88e4b7ca94e7.png)

* `CODALAB_URL` can be changed if not testing locally.

* `USERNAME` and `PASSWORD` should correspond with the user being tested.

* Run the `get_submission_details.py --phase <id>` script with the ID of the phase containing the desired submission.

* Find the ID of the desired submission.

* Run the `get_submission_details.py --submission <id>` script with the desired submission ID.
   * The output of the script should be a submission object and a submission `get_details` object. This data can be used view scores, get prediction results, ect.

* Run the `get_submission_details.py --submission <id> -v` to save a zip containing previous info plus the original submission and logs.
   * `--output <PATH>` can be used to choose where to save the zip file. Otherwise, it will be saved in the current directory.
---

## rerun_submission.py
Robot users have the unique permission to rerun anyone's submission on a specific task. This enables clinicians to test pre-made solutions on private datasets that exist on tasks that have no competition.

* Configure the [`rerun_submission.py`](https://github.com/codalab/competitions-v2/blob/develop/docs/example_scripts/rerun_submission.py) options before running.

![Rerun Submission Options](https://user-images.githubusercontent.com/39388873/89593680-a0f37500-d804-11ea-9bc0-88e4b7ca94e7.png)

* `CODALAB_URL` can be changed if not testing locally.

* `USERNAME` and `PASSWORD` should correspond with the user being tested.

#### Running the script

1. Create a competition that allows robots, and create a user marked as a robot
   user. Use that username and password below.


2. Get into a python3 environment with requests installed


3. Review this script and edit the applicable variables, like...

    ```
    CODALAB_URL
    USERNAME
    PASSWORD
    ...
    ```


4. Execute the contents of this script with no additional command line arguments with
   the command shown below:

    `./rerun_submission.py`

   The script is built to assist the user in the selection of the submission that will be re-run.


5. After selecting a submission ID from the list shown in the previous step, add that ID to
   the command as a positional argument as shown below.

    `./rerun_submission.py 42`

   The script will assist the user in the selection of a task ID.


6. After selecting both a submission ID and a task ID, run the command again with both arguments to
   see a demonstration of a robot user re-running a submission on a specific task.

   e.g.

   `./rerun_submission.py 42 a217a322-6ddf-400c-ac7d-336a42863724`
