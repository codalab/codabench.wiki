# V2 Yaml Structure

This page describes all the attributes in the Codalab competition definition language, using [YAML](https://yaml.org). This is used to create configuration files in Codalab competition bundles.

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
- **end:** Datetime string for the end of a the phase (optional for _last phase only._ If not supplied for the final phase, that phase continue indefinitely)
- **tasks:** An array of numbers pointing to the index of any defined tasks relevant to this phase (see tasks for more information)


#### Optional
- **index:** Integer for noting the order of phases, Phases _must_ be sequential, without any overlap. If indexes are not supplied, ordering will be assumed by declaration order.
- **max_submissions:** Total submissions allowed per participant for the entire phase
- **max_submissions_per_day:** Submission limit for each participant for a given day
- **auto_migrate_to_this_phase:** Cannot be set on the first phase of the competition. This will re-submit all successful submissions from the previous phase to this phase at the time the phase starts.
- **execution_time_limit_ms:** Execution time limit for submissions, given in milliseconds. Default is 600.

```yaml
phases:
  - index: 0
    name: Development Phase
    description: Tune your models
    start: 2019-12-12
    end: 2020-02-01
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
#### Optional

## Solutions
#### Required
#### Optional

## Leaderboards
#### Required
#### Optional
