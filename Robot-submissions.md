This script is designed to test the Robot Submissions feature. Robot users should be able to submit to bot-enabled competitions without being admitted as a participant.


# Using the Scripts:

## Setup:

* Create a competition with robot submissions enabled

  [Example competition bundle](https://github.com/codalab/competitions-v2/blob/develop/src/tests/functional/test_files/competition.zip)


![Edit Competition Page Allow Bots Checkbox](https://user-images.githubusercontent.com/39388873/87486437-3037af00-c5f0-11ea-8edf-e758c969ab84.jpeg)

* Create a user and enable the bot user flag on the django admin page.

![Admin Page Is Bot Checkbox](https://user-images.githubusercontent.com/39388873/87486786-e9968480-c5f0-11ea-997f-b3a875f7f7d1.jpeg)

---

## get_competition_details.py:

* Inside the [`get_competition_details.py`](https://github.com/codalab/competitions-v2/blob/develop/docs/example_scripts/get_competition_details.py) script, configure these options:

![image](https://user-images.githubusercontent.com/39388873/89593505-32aeb280-d804-11ea-9262-7594958f1cfe.png)

* `CODALAB_URL` can be changed if not testing locally.

* Run the `get_competition_details` script with no arguments.

* Find the competition you want to test on.

* Run the `get_competition_details` script again with the competition id as the only argument.

* Find the phase you want to test on.

* If you want to use the task selection feature, run the script again with the competition id as the first argument and the phase id as the second argument.

* Select the task you would like to run your submission on.

* Use the phase id and task ids to configure `example_submission.py`.

---

## example_submission.py:

* Inside the [`example_submission.py`](https://github.com/codalab/competitions-v2/blob/develop/docs/example_scripts/example_submission.py) script, configure these options:

![Submission Example Options](https://user-images.githubusercontent.com/39388873/89591433-03497700-d7ff-11ea-8016-517408ba4a4a.png)

* `CODALAB_URL` can be changed if not testing locally.

* `USERNAME` and `PASSWORD` should correspond with the user being tested.

* `PHASE_ID` should correspond with the phase being tested on.

* `TASK_LIST` can be used to submit to specific tasks on a phase. If left blank, the submission will run on all tasks.

* `SUBMISSION_ZIP_PATH` should be changed if testing on anything but the default "Classify Wheat Seeds" competition. An example submission can be found [here](https://github.com/codalab/competitions-v2/blob/develop/src/tests/functional/test_files/submission.zip).

* Run this script in a python3 environment with requests installed.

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
   * `--output <PATH>` can be used to choose where to save the zip file. Otherwise it will be saved in the current directory.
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


5. After selecting a submission id from the list shown in the previous step, add that id to
   the command as a positional argument as shown below.

    `./rerun_submission.py 42`

   The script will assist the user in the selection of a task id.


6. After selecting both a submission id and a task id, run the command again with both arguments to
   see a demonstration of a robot user re-running a submission on a specific task.

   e.g.

   `./rerun_submission.py 42 a217a322-6ddf-400c-ac7d-336a42863724`
