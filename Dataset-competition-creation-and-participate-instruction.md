# The wiki has moved ! 
# This wiki is no longer maintained. Please go to the new link for an updated wiki : [https://docs.codabench.org](https://docs.codabench.org)


- [The wiki has moved !](#the-wiki-has-moved-)
- [This wiki is no longer maintained. Please go to the new link for an updated wiki : https://docs.codabench.org](#this-wiki-is-no-longer-maintained-please-go-to-the-new-link-for-an-updated-wiki--wikicodabenchorg)
- [Overview](#overview)
- [Overall process](#overall-process)
- [Differences from the code submission competition](#differences-from-the-code-submission-competition)
  - [For the competition creator](#for-the-competition-creator)
    - [1. Input data](#1-input-data)
    - [2. Ingestion program](#2-ingestion-program)
  - [For the competition participant](#for-the-competition-participant)

# Overview
This page focuses on how to create a dataset contest via bundle and make submission for dataset competition

# Overall process
The brief process can be summarized in the following diagram![](https://github.com/AuroraLauu/gitlecture/blob/master/0.png)

There are two main parts:
- the contest organizer creates the dataset competition by uploading a bundle (For more information on how to create a contest via bundle, and the definition of bundle, you can refer to this link [Competition-Creation:-Bundle](https://github.com/codalab/competitions-v2/wiki/Competition-Creation:-Bundle))

- Competition participant submission dataset

# Differences from the code submission competition
## For the competition creator
The main difference is the definition of the bundle, which differs from the code commit bundle in 2 ways

### 1. Input data
![](https://github.com/AuroraLauu/gitlecture/blob/master/1.jpg)
- In the code submission, input data folder is filled with the dataset files

- In the dataset submission, input data folder is filled with the sample code submission files(NB: the sample code submission file is the algorithm file to be submitted by the participants in the code submission.)

### 2. Ingestion program
![](https://github.com/AuroraLauu/gitlecture/blob/master/6.jpg)
![](https://github.com/AuroraLauu/gitlecture/blob/master/2.jpg)
- Unlike the code submission, we need to switch the position of the variables $input and $submission_program
- In a dataset submission competition, the contents of $submission_program is the dataset submitted by the participant, and the contents of $input is the competition creator's built-in sample code submission.

## For the competition participant
![](https://github.com/AuroraLauu/gitlecture/blob/master/4.jpg)
- The left-hand side of the image above shows the contents of the documents that competition participants need to prepare for the code submission competition

- the right-hand side of the image above shows the contents of the documents that competition participants need to prepare for the dataset submission competition

- The competition creator needs to define the bundle by specifying the content of the dataset file to be uploaded 

- For example, the right-hand side of the picture shows the contents of the dataset file required for the HADACA competition to run.

- Therefore, when competition participants upload their dataset submission, the zip file must contain all the files shown on the right side of the picture above.

