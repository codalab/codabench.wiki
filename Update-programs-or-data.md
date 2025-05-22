# Update programs or data

In this page, you'll learn how to update critical elements of your benchmark like the scoring program or the reference data, while your benchmark is already up and running.

For a general overview of resources management, [click here](https://github.com/codalab/codabench/wiki/Resource-Management).

If order to update your programs or data, you have two approaches:
- A. Edit an existing Task (simpler and straightforward)
- B. Create a new Task

Let's see both approach in detail.

# A. Edit an existing Task

1. Make local changes to the elements you want to update: scoring program, ingestion program, input data, reference data...

2. Zip the new version of your program or data. **Make sure to zip the files at the root of the archive, without zipping the folder structure.**

3. Go to Resources

<img width="600" alt="Capture d’écran 2025-05-22 à 12 51 03" src="https://github.com/user-attachments/assets/c3679b14-444f-4718-ae4a-ac0d5f297b76" />

4. Go to "Datasets and Programs" and click on "Add Dataset/Program"

<img width="1199" alt="Capture d’écran 2025-05-22 à 12 51 27" src="https://github.com/user-attachments/assets/879ae590-498b-49cf-9872-77c15e4b5dae" />

5. Fill in the form: Name the new program or dataset, select the type (scoring program, input data, etc.), and select your ZIP file

<img width="983" alt="Capture d’écran 2025-05-22 à 12 52 20" src="https://github.com/user-attachments/assets/3f1dc4a3-f90d-4497-abce-ff3b8960278f" />

6. Update the Task used by your benchmark

Still on "Resources" page, go to the "Task" tab. Find the task you want to edit. In order to recognize it, make sure it is marked as "In Use", and click to see more information and make sure it is related to the right benchmark.

Then click on the pencil symbol to edit it:
<img width="1174" alt="Capture d’écran 2025-05-22 à 12 56 30" src="https://github.com/user-attachments/assets/25b506f9-dc9b-4ffc-8c2a-8c8bb95b3149" />

Start typing the name of your new program or dataset in the corresponding field and select it, then save.

**Done!** Your task is updated and its new version will be triggered by new submissions. You don't need to update the benchmark/competition for the change to take effect.


# B. Create a new Task

TODO