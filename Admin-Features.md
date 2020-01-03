# Overview

## Organizer Admin Features

### Submissions
To access these features, simply visit the competition detail page, click the admin access icon, and select manage submissions. From here you can:
 - Delete submissions
 - Re-run submissions
 - Set a submissions score
 - Force a submission to leaderboard

You can also view the logs, and all output associated with a submission.

### Participants
To access these functions, simply visit the participants page. From here you should be able to:
 - Email all participants
 - Approve/Deny participants
 - Revoke participants

## Site-Wide Admin Features

### RabbitMQ Management
The RabbitMQ management tool allows you to the status of various queues, virtual hosts, and jobs. By default you can access it at: `http://<your_codalab_instance>:15672/`. The username/password is your RabbitMQ env-var settings for username and password. The port is hard-set in `docker-compose` to 15672, but you can always change this if need be manually. For more information, see:
https://www.rabbitmq.com/management.html

### Flower Management
Flower is a web based tool for monitoring and administrating Celery clusters. By default you can access the Flower web portal at `http://<your_codalab_instance>:5555/`. The username/password is your Flower env-var settings for username and password. 5555 is the default port, and cannot be changed without editing the `docker-compose.yml`file.

For more information on flower, please visit:
https://flower.readthedocs.io/en/latest/

## Utility/Shell Based Admin Features
If you're running your own codalab instance, there are many utility commands, and ways to access the application directly. Inside the `django` container (`docker-compose exec django bash`) you can use `python manage.py help` to display all available commands and a brief description. By far the most useful are `createsuperuser` and `shell/shell_plus`. 