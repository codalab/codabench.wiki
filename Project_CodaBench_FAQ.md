# The wiki has moved ! 
# This wiki is no longer maintained. Please go to the new link for an updated wiki : [https://docs.codabench.org](https://docs.codabench.org)


- [The wiki has moved !](#the-wiki-has-moved-)
- [This wiki is no longer maintained. Please go to the new link for an updated wiki : https://docs.codabench.org](#this-wiki-is-no-longer-maintained-please-go-to-the-new-link-for-an-updated-wiki--wikicodabenchorg)
- [Frequently Asked Questions](#frequently-asked-questions)
- [General questions](#general-questions)
    - [What is Codabench for?](#what-is-codabench-for)
    - [Can CodaLab competitions be privately hosted?](#can-codalab-competitions-be-privately-hosted)
    - [How to change my username?](#how-to-change-my-username)
    - [How to make a task public or use public tasks from other users?](#how-to-make-a-task-public-or-use-public-tasks-from-other-users)
    - [How to delete my account?](#how-to-delete-my-account)
- [Technical questions](#technical-questions)
    - [Server Setup Issues](#server-setup-issues)
    - [A library is missing in the docker environment. What do to?](#a-library-is-missing-in-the-docker-environment-what-do-to)
      - [How does CodaLab user dockers?](#how-does-codalab-user-dockers)
        - [For participants](#for-participants)
        - [For organizers](#for-organizers)
    - [Emails are not showing up in my inbox for registration](#emails-are-not-showing-up-in-my-inbox-for-registration)
    - [Robots and automated submissions?](#robots-and-automated-submissions)

# Frequently Asked Questions

# General questions

### What is Codabench for?

<details>
<summary>Click here to see answer</summary>

Codabench benchmarks are aimed at researchers, scientists and other professionals who want to track algorithm performance via benchmarks or have participants participate in a competition to find the best solution to a problem. We run a free public instance at [https://www.codabench.org/](https://www.codabench.org/) and the raw code is on [Github](https://github.com/codalab/codabench).
</details>

### Can CodaLab competitions be privately hosted?

<details>
<summary>Click here to see answer</summary>

Yes, you can host your own CodaLab instance on a private or hosted server (e.g. Azure, GCP or AWS). For more information, see [how to deploy Codabench on your server](https://github.com/codalab/codabench/wiki/How-to-deploy-Codabench-on-your-server) and [local installation](https://github.com/codalab/codabench/wiki/Codabench-Installation) guide. However, most benchmark organizers do NOT need to run their own instance. If you run a computationally demanding competition, you can hook up your own [compute workers](https://github.com/codalab/codabench/wiki/Compute-Worker-Management---Setup) in the backend very easily. 
</details>

### How to change my username?

<details>
<summary>Click here to see answer</summary>

You cannot change your username BUT you can change your display name which will then be displayed instead of your username. To change your display name, follow these instructions:

1. Login to Codabench
2. Click your username in the top right corner
3. Click `Edit Profile` in the list
4. Set a display name you want to use
5. Click `Submit` button to save changes
</details>

### How to make a task public or use public tasks from other users?

<details>
<summary>Click here to see answer</summary>

Follow the detailed instruction [here](https://github.com/codalab/codabench/wiki/Public-Tasks-and-Tasks-Sharing) to know how you can make your task public and use other public tasks in your competitions.
</details>

### How to delete my account?

Coming soon.


***

# Technical questions

### Server Setup Issues

> Many technical FAQ are already located in the [deploy your own server instructions.](https://github.com/codalab/codabench/wiki/How-to-deploy-Codabench-on-your-server)

Questions already answered there:
* Getting `Invalid HTTP method` in django logs.
* I am missing some static resources (css/js) on front end.
* CORS error when uploading bundle.
* Logos don't upload from minio.
* Compute worker execution with insufficient privileges
* Securing Codabench and Minio


### A library is missing in the docker environment. What do to?

<details>
<summary>Click here to see answer</summary>

#### How does CodaLab user dockers?

When you submit code to the Codabench platform, your code is executed inside a docker container. This environment can be exactly reproduced on your local machine by downloading the corresponding docker image.

##### For participants
- If you are a **competition participant**, contact the competition organizers to ask them if they can add the missing library or program. They can either accept or refuse the request.

##### For organizers
- If you are a **competition organizer**, you can select a different competition docker image. If the default docker image (`codalab/codalab-legacy:py37`) does not suits your needs, you can either:
    - Select another image from DockerHub
    - Create a new image from scratch
    - Edit the default image and push it to your own DockerHub account

[More information here](https://github.com/codalab/codabench/wiki/Competition-docker-image).
</details>

### Emails are not showing up in my inbox for registration

<details>
<summary>Click here to see answer</summary>

When deploying a local instance, the email server is not configured by default, so you won't receive the confirmation email during signup. In `.env` towards the bottom you will find:
```bash
# Uncomment to enable email settings
#EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
#EMAIL_HOST=smtp.sendgrid.net
#EMAIL_HOST_USER=user
#EMAIL_HOST_PASSWORD=pass
#EMAIL_PORT=587
#EMAIL_USE_TLS=True
```
Uncomment and fill in SMPT server credentials. A good suggestion if you've never done this is to use [sendgrid](https://sendgrid.com/).
</details>

### Robots and automated submissions?

<details>
<summary>Click here to see answer</summary>

What about robot policy, reckless, or malicious behavior?
Codabench does not forbid the use of [robots](https://github.com/codalab/codabench/wiki/Robot-submissions) (bots) to access the website, provided that it is not done with malicious intentions to disturb the normal use and jam the system. A user who abuses their rights by knowingly, maliciously, or recklessly jamming the system, causing the system to crash, causing loss of data, or gaining access to unauthorized data, will be banned from accessing all Codalab services.
</details>

