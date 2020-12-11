[Codabench](https://codabench.org) (also known as Codalab-competitions v2) is an upgraded version of the [Codalab-competitions v1](https://competitions.codalab.org/) plaform, allowing you to create either **competitions** or **benchmarks**. A benchmark is essentially an **ever-lasting competition** with **multiple tasks**, for which a participant can make **multiple entries** in the result table.

This getting started tutorial shows a **simple example** of how to create a competition. Advanced users should check [fancier examples](https://github.com/codalab/competitions-v2/tree/codabench/sample_bundle/src/tests/functional/test_files/AutoWSL_sample) and [the full documentation](https://github.com/codalab/competitions-v2/wiki).

1. GET READY
	- Create a [Codabench](https://codabench.org) account (if not done yet)
	- Download the [sample competition](https://github.com/codalab/competitions-v2/blob/21d69f03c5738df690eb891ea5d27083b455a581/docs/competition.zip) and the [sample submission](https://github.com/codalab/competitions-v2/blob/21d69f03c5738df690eb891ea5d27083b455a581/docs/submission.zip).
	- Do not unzip them.

1. CREATE A COMPETITION 
	- From the front page of [Codabench](https://codabench.org), in the top menu, go to the **Benchmark > Management** 
	- Click the green **Upload** button at the top right.
	- Upload the (zipped) sample competition bundle => this will create your competition. It should look like [THIS](https://www.codabench.org/competitions/206/).

1. MAKE CHANGES
	- Click on the **Edit** gray button at the top the enter the editor.
	- Make small changes:
        - change the logo in the **Details** tab to another png of jpg file.
        - change the end date in the **Phases** tab: if the competition is terminated, you will not be able to make submissions.
	- Save your changes and verify that they have become effective.

1. MAKE A SUBMISSION
	- In your competition page, go to the tab **My submissions**
	- Submit the (zipped) sample submission bundle you downloaded.
	- When your submission finishes, go to the **Result tab** to check it shows up on the leaderboard.
        - Warning: in some competitions, submissions successfully processed do not automatically get pushed to the leaderboard,  

1. PUBLISH YOUR COMPETITION
        - If you want to make your competition visible to all, you must publish it by checking the **Publish** box at the very bottom of the editor **Details** page.
        - If you publish your competition, it should now be visible when you are not logged in, at the URL of your competition page.


You are done with this simple tutorial.
Next, check the more [advanced tutorial](https://github.com/codalab/competitions-v2/tree/develop/docs/tutorial).