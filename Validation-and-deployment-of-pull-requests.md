# The wiki has moved ! 
# This wiki is no longer maintained. Please go to the new link for an updated wiki : [https://docs.codabench.org](https://docs.codabench.org)


# Validation and deployment of pull requests

The main steps are:

- [The wiki has moved !](#the-wiki-has-moved-)
- [This wiki is no longer maintained. Please go to the new link for an updated wiki : https://docs.codabench.org](#this-wiki-is-no-longer-maintained-please-go-to-the-new-link-for-an-updated-wiki--wikicodabenchorg)
- [Validation and deployment of pull requests](#validation-and-deployment-of-pull-requests)
- [1. Local testing and validation of the changes](#1-local-testing-and-validation-of-the-changes)
    - [Setup](#setup)
    - [Testing](#testing)
    - [Merging](#merging)
- [2. Update the test server](#2-update-the-test-server)
    - [Log into the server](#log-into-the-server)
    - [Pull the last change](#pull-the-last-change)
    - [Restart Django](#restart-django)
    - [Database migration](#database-migration)
    - [Collect static files](#collect-static-files)
    - [Final testing](#final-testing)
- [3. Merge develop into master](#3-merge-develop-into-master)
- [4. Update the production server](#4-update-the-production-server)
- [5. Creating a Release](#5-creating-a-release)
- [TODO](#todo)



# 1. Local testing and validation of the changes

### Setup

Required:
- "Maintain" role on the repository
- A working local installation

Pull the changes, checkout the branch you are testing and deploy your local instance:

```
cd codabench
git pull
git checkout branch
docker compose up -d
```

If necessary, migrate and collect static files (see https://github.com/codalab/codabench/wiki/Codabench-Installation).

💡 _Remark: if the branch with the changes is from an external repository, you can create a branch in Codabench's repository and make a first merging into this new branch. Then, you'll be able to merge the new branch into master. This way, the automatic tests will be triggered._
_EDIT: It may be possible to trigger the tests even if the branch is external. To be confirmed._

### Testing

Here is the usual checklist in order to validate the pull request:

<img width="237" alt="Capture d’écran 2023-12-07 à 16 48 32" src="https://github.com/codalab/codabench/assets/11784999/3b003311-df9b-42bb-9c20-0d3231db328a">

The contributor may have provided guidelines for testing that you should follow.
In addition to this:
- Testing must be thorough, really trying to break the new changes. Try as many use cases as possible. Do not trust the contributor.
- In addition to the checklist of the PR, you can follow this checklist to check that the basic functionalities of the platform are still working: [manual validation](https://github.com/codalab/codabench/wiki/manual-validation)

### Merging

Once everything is validated, merge the pull request.
If there are many minor commits, use "squash and merge" to merge them into one.

<img width="690" alt="Capture d’écran 2023-12-07 à 16 57 16" src="https://github.com/codalab/codabench/assets/11784999/eaedaeae-1690-473b-8934-dc92271917c1">

You can then safely click on `Delete branch`. It is a good practice to keep the project clean.


# 2. Update the test server

Here are the necessary steps to update the Codabench server to reflect the last changes. We prodive here general guidelines that work for both the test server and the production server.

### Log into the server
```
ssh codabench-server
cd /home/codalab/codabench
```

Replace `codabench-server` by your own SSH host setting, or the IP address of the server.

**Optional:** use codalab user account
```
sudo su codalab
```

### Pull the last change

**On the test server always stay on `develop` branch. On the production server, always stay on `master` branch.**
```
docker compose down
git status
git pull
docker compose up -d
```

### Restart Django
```
docker compose stop django
docker compose rm django
docker compose create django
docker compose start django
```

If `docker compose` does not exist, use `docker-compose`.

### Database migration 

```
docker compose exec django ./manage.py migrate
```

**Do not use `makemigrations`.** _Remark: [we need to solve the migration files configuration](https://github.com/codalab/codabench/issues/1109). In the meantime, `makemigrations --merge` may be needed._

### Collect static files
```
docker compose exec django ./manage.py collectstatic --noinput
```

### Final testing

- Access the platform from your browser
- You may need a hard refresh (Maj + R) so the changes take effect.
- Check that everything is working fine, the new changes, and the basic functionalities of the platform


# 3. Merge develop into master

Once some pull requests (~3 - 10) were merged into `develop`, we can prepare a merge into `master`.
Simply create a new pull request from Github interface, selecting `master` as the base branch:

<img width="488" alt="Capture d’écran 2023-12-07 à 16 45 53" src="https://github.com/codalab/codabench/assets/11784999/c1fd3ba3-f3a8-457b-a0fd-c664ae7e361d">

In the text of the PR, link all relevant PR made to develop, and indicate the URL of the test server. 
Example: https://github.com/codalab/codabench/pull/1166

# 4. Update the production server

Same procedure as [2. Update the test server](#2-update-the-test-server), but on the production server.

**Do not forget to access the platform and perform a final round of live testing after the deployment.**
# 5. Creating a Release
Once the develop branch has been merged into master, it is possible to use the Github interface to tag the commit of the merge and create a release containing all the changes as well as manual interventions if needed.

For this, you will need to go to the [release page](https://github.com/codalab/codabench/releases) and click on `Draft a new release`
![image](https://github.com/user-attachments/assets/88c04254-7333-4aea-8351-95ab83e02eaa)

Afterwards, you click on `Choose a tag` and enter the tag you want to create (in this exemple, 1.17.0 which doesn't exist yet)
![image](https://github.com/user-attachments/assets/bfeb57be-c926-4da2-bb0e-7ff00193872f)

You can then choose the targeted branch to create the tag on (`master` in our case) and then click on `Generate release notes`
Github will automatically generate releases based on the new commits compared to the last tag.

![image](https://github.com/user-attachments/assets/29e74b35-7e47-4a6a-b85c-341f4bf9fa96)

You can then change the text format however you like, as well as add things like Manual Intervention if there are any.

When you are done, you publish the release.

![image](https://github.com/user-attachments/assets/000c3096-13b4-4d25-a8e1-efcba0fb75fd)


# TODO

Add a note about:
- Merging the github action PR to update the release tag