This page describes all the attributes in the Codalab competition definition language, using [YAML](https://yaml.org). This is used to create configuration files in Codalab competition bundles.

[Iris competition Yaml file example!](https://github.com/codalab/competition-examples/blob/master/v2/iris/competition.yaml)

## Versioning

A version for the yaml is required as this platform can support multiple versions of a `competition.yaml` file. For examples of v1.5 bundles, look [here](https://github.com/codalab/codalab-competitions/wiki/Organizer_Codalab-competition-YAML-definition-language). For all v2 style competition bundles, be sure to add `version: 2` to the top of the competition.yml file.

**Note:** Not all features of v1.5 competitions are currently supported in v2. 

## Competition Properties
#### Required
- **title:** Title of the competition
- **image:** File path of competition logo, relative to competition.yaml 
- **terms:** File path to a markdown or html page containing the terms of participation participants must agree to before joining a competition

#### Optional
- **description:** A brief description of the competition
- **registration_auto_approve:** True/False. If True, participation requests will not require approval by competition administration. Defaults to False
- **docker_image:** Can specify a specific docker image for the competition to use. Defaults to `codalab/codalab-legacy:py3`
- **queue:** Queue submissions are sent to. Can be used to specify competition specific compute workers. Defaults to the standard queue shared by all competitions.
- **enable_detailed_results:** True/False. If True, competition will watch for a `detailed_results.html` file and send its contents to storage.



```yaml
version: 2
title: Compute Pi
description: Calculate pi to as many digits as possible, as quick as you can.
image: images/pi.png
terms: pages/terms.md
registration_auto_approve: True
```

## Pages
#### Required
- **title:** String that will be displayed in the competition detail page as the title of the page
- **file:** File path to a markdown or html page relative to competition.yaml containing the desired content of the page. 

```yaml
pages:
  - title: Welcome
    file: welcome.md
  - title: Getting started
    file: pages/getting_started.html
```

## Phases
#### Required
- **name:** Name of the phase
- **start:** Datetime string for the start of the competition. Isoformat strings are recommended. Date formats like `9/12/19` are acceptable, but will be evaluated as `mm/dd/yy`. 
- **end:** Datetime string for the end of a the phase (optional for _last phase only._ If not supplied for the final phase, that phase continues indefinitely)
- **tasks:** An array of numbers pointing to the index of any defined tasks relevant to this phase (see tasks for more information)


#### Optional
- **index:** Integer for noting the order of phases, Phases _must_ be sequential, without any overlap. If indexes are not supplied, ordering will be assumed by declaration order.
- **max_submissions:** Total submissions allowed per participant for the entire phase
- **max_submissions_per_day:** Submission limit for each participant for a given day
- **auto_migrate_to_this_phase:** Cannot be set on the first phase of the competition. This will re-submit all successful submissions from the previous phase to this phase at the time the phase starts.
- **execution_time_limit_ms:** Execution time limit for submissions, given in milliseconds. Default is 600.
- **hide_output:** True/False. If True, stdout/stderr for all submissions to this phase will be hidden from users who are not competition administrators or collaborators.

```yaml
phases:
  - index: 0
    name: Development Phase
    description: Tune your models
    start: 2019-12-12
    end: 2020-02-01
    execution_time_limit_ms: 1200
    tasks:
      - 0
  - index: 1
    name: Final Phase
    description: Final testing of your models
    start: 2020-02-02
    auto_migrate_to_this_phase: True
    tasks:
      - 1
```

## Tasks
#### Required
- **index:** Number used for internal reference of the task, pointed to by solutions(below) and phases(above)
- **name:** Name of the Task
- **scoring_program:** File path relative to `competition.yaml` pointing to a `.zip` file or an unzipped directory, containing the scoring program

OR

- **key:** UUID of a task already in the database. **If key is provided, all fields other than index will be ignored**

#### Optional
- **description:** Brief description of the task
- **input_data:** File path to the data to be provided during the prediction step 
- **reference_data:** File path to the data to be provided to the scoring program
- **ingestion_program:** File path to the ingestion program files
- **ingestion_only_during_scoring:** True/False. If true, the ingestion program will be run in parallel with the scoring program, and can communicate w/ the scoring program via a shared directory

```yaml
tasks:
  - index: 0
    name: Compute Pi Developement Task
    description: Compute Pi, focusing on accuracy
    input_data: dev_phase/input_data/
    reference_data: dev_phase/reference_data/
    ingestion_program: ingestion_program.zip
    scoring_program: scoring_program.zip
  - index: 1
    name: Compute Pi Final Task
    description: Compute Pi, speed and accuracy matter
    input_data: final_phase/input_data/
    reference_data: final_phase/reference_data/
    ingestion_program: ingestion_program.zip
    scoring_program: scoring_program.zip
```

## Solutions
#### Required
- **index:** Index number of solution
- **tasks:** Array of the tasks (referenced internally) for which this solution applies.
- **path:** File path to `.zip` or directory containing the solution data.

```yaml
solutions:
  - index: 0
    path: solutions/solution1.zip
    tasks: 
    - 0
    - 1
  - index: 1
    path: solutions/solution2/
    tasks:
    - 0
```

## Fact Sheet
### Optional
- **fact_sheet:** JSON for asking metadata questions about each submission when they are submitted
   - **Boolean:** "<KEY>": [true, false],
   - **Text Field:** "<KEY>": "",
   - **Selection:** "<KEY>": ["Value1","Value2","Value3",...,"ValueN"]
     - TIP: If you want this selection to be optional you can add "" as an option. ex. ["", "Value1", ...]
```yaml
fact_sheet:
    {
    "is_something": [true, false],
    "any_choice": "",
    "multiple_choice": ["option1","option2","option3","other"]
    }
```


## Leaderboards
### Leaderboard Details
#### Required
- **title:** Title of leaderboard
- **key:** Key for scoring program to write to
- **columns:** An array of columns (see column layout below)
#### Optional
- **hidden:** True/False. If True, the contents of this leaderboard will be hidden to all users who are not competition administrators or collaborators.

### Column Details
#### Required
- **title:** Title of the column
- **key:** Key for the scoring program to write to
- **index:** Number specifying the order the column should show up on the leaderboard
#### Optional
- **sorting:** sorting order for the column: Descending(desc) or Ascending(asc)
  - Ascending: smaller scores are better
  - Descending: larger scores are better
- **computation:** computation to be applied *must be accompanied by computation indexes*
  - computation options: sum, avg, min, max
- **computation_indexes:** an array of indexes of the columns the computation should be applied to
```yaml
leaderboard:
  - title: Results
    key: main
    columns:
      - title: Accuracy Score 1
        key: accuracy_1
        index: 0
        sorting: desc
      - title: Accuracy Score 2
        key: accuracy_2
        index: 1
        sorting: desc
      - title: Max Accuracy
        key: max_accuracy
        index: 2
        sorting: desc
        computation: max
        computation_indexes:
          - 0
          - 1
      - title: Duration
        key: duration
        index: 3
        sorting: asc
```