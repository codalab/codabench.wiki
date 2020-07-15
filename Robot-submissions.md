This script is designed to test the Robot Submissions feature. Robot users should be able to submit to bot-enabled competitions without being admitted as a participant.


# TODO:
- [ ] Add `get_competition_details.py` details


### Using the Script:

* Create a competition with robot submissions enabled

![Edit Competition Page Allow Bots Checkbox](https://user-images.githubusercontent.com/39388873/87486437-3037af00-c5f0-11ea-8edf-e758c969ab84.jpeg)

* Create a user and enable the bot user flag on the django admin page.

![Admin Page Is Bot Checkbox](https://user-images.githubusercontent.com/39388873/87486786-e9968480-c5f0-11ea-997f-b3a875f7f7d1.jpeg)

* Inside the [example script](https://github.com/codalab/competitions-v2/blob/develop/src/example_scripts/example_submission.py), configure these options:

![Submission Example Options](https://user-images.githubusercontent.com/39388873/87486998-632e7280-c5f1-11ea-9103-3a9f2b5b14b2.png)

* `CODALAB_URL` can be changed if not testing locally.

* `USERNAME` and `PASSWORD` should correspond with the user being tested.

* `PHASE_ID` should correspond with the phase being tested on.

* `SUBMISSION_ZIP_PATH` should be changed if testing on anything but the default "Classify Wheat Seeds" competition.

* Run this script in a python3 environment with requests installed.