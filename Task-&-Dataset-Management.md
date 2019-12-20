# Overview
This page is where you will create, edit, and manage tasks and datasets. Datasets that have been created by bundle upload can be show here as well.

For a general breakdown of the roles of different types of datasets, see this link: [Competition Bundle Structure: Data types and their role](https://github.com/codalab/competitions-v2/wiki/Competition-Bundle-Structure#data-types-and-their-role)

![wip_codalab_v2_task_management_label](https://user-images.githubusercontent.com/28552312/71229509-a82c3980-229a-11ea-8267-db8a6e774c3b.png)

![image](https://user-images.githubusercontent.com/28552312/71229794-ca728700-229b-11ea-9958-568485086d80.png)

1) Navigation tabs
1) Search Inputs
   - Text search
   - Type filtering (Dataset only)
   - Show Auto Created/Show Public Tasks
1) Add Dataset/Task
1) Delete Button
1) Pagination

## Navigation Tabs
The navigation tabs are used to switch between the dataset management, and task management views (Does not change the page).

## Search Inputs
The search inputs are used to filter for specific datasets/tasks, or ones matching the criteria you set (Only yours or those that are public).

### Text Search
Used for text matching. Use this if you know the name of the dataset you are looking for.

### Type filtering (Dataset only)
Use this to filter for specific types of datasets. For example if you want to find your last submission, if you filter the type by submission, the first one should be the last submission made.

### Show Auto Created (Dataset only)
When checked, this checkbox enables displaying datasets that were made through processing competition bundles, and other methods besides using the site's form interfaces.

### Show Public Tasks (Task only)
This will enable showing all tasks marked as public.

## Add Dataset:

![image](https://user-images.githubusercontent.com/28552312/71230083-f93d2d00-229c-11ea-9533-d6b8f46fc505.png)

Clicking the "Add Datset" button will bring up the above modal/form used to create (or edit) datasets. The following fields are available:
- Name: The name for your dataset
- Description: The description for your dataset
- Type: The type of the dataset
- File: A zip archive containing your datset

## Add Task:

![image](https://user-images.githubusercontent.com/28552312/71230169-651f9580-229d-11ea-84fa-a5d6afef6789.png)
![image](https://user-images.githubusercontent.com/28552312/71230228-a7e16d80-229d-11ea-9da4-6c36e1b58fd5.png)

Clicking the "Add Task" button will bring up the above modal/form used to create (or edit) datasets. The following fields are available under the first tab "Details":

- Name: The name for your task
- Description: The description for your task

More fields are available under the dataset section. They are:
- Scoring Program: A text input field to search for a scoring program by name
- Ingestion Program: A text input field to search for an ingestion program by name
- Reference Data: A text input field to search for a reference data by name
- Input Data: A text input field to search for an input data by name

## Delete Button:
Used to delete a task or a dataset. There is a confirmation dialogue.

## Pagination:
Used to move between different pages of the table. 
