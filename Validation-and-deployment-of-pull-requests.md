# Validation and deployment of pull requests

The main steps are:

1. Local testing and validation of the changes
2. Update the test server
3. Merge develop into master
4. Update the production server



### 1. Local testing and validation of the changes

        "Maintain" role is needed on the repository

        A working local installation is needed

        Testing must be thorough, really trying to break the new changes. Do not trust the contributor.

        In addition to the checklist of the PR, follow this checklist: https://github.com/codalab/codabench/wiki/manual-validation

        Use "squash and merge" if there are too many commits


### 2. Update the test server
    
        After the deployment, live testing on the online platform must be done (a hard refresh may be needed)


### 3. Merge develop into master

...

### 4. Update the production main server

Same procedure as 2.