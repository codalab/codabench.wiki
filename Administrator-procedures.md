# Administrator procedures

### :warning: Restart Codabench stack :warning: 

By default, Codabench uses Caddy with Let's Encrypt certificate for serving HTTPS. Let's Encrypt has the limit of 5 certificates (duplicate) per week and the limit of 5 failures per account, per hostname, per hour. Therefore, you should not restart Codabench stack too many times per week by using command `docker-compose down` and `docker-compose up -d`. Because, everytime Caddy container restated, it requests Let's Encrypt new certificate. If your requests exceed the rate limits, you will be banded for a week. (See more at : https://letsencrypt.org/docs/rate-limits/)

During the development, if you want to update or restart some services (e.g : django), you should follow the bellowing steps:

```
docker-compose stop django
docker-compose rm django # remove old django container
docker-compose create django # create new django container with the changes from your development
docker-compose start django
```

This procedure helps you update changes of your development on Django without restarting all Codabench stack (included Caddy).

### Give superuser privileges to an user

With superuser privileges, the user can edit any benchmark and can access the Django admin interface.

```python
docker-compose exec django ./manage.py shell_plus
>>> u = User.objects.get(username='<USERNAME>') # can also use email
>>> u.is_staff = True
>>> u.is_superuser = True
>>> u.save()
```

### Increase user quota

```python
docker-compose exec django ./manage.py shell_plus
>>> u = User.objects.get(username='<USERNAME>') # can also use email
>>> u.quota = u.quota * 3
>>> u.save()
```

### Migration

```
docker-compose exec django ./manage.py makemigrations
docker-compose exec django ./manage.py migrate
```

### Collect static files

```
docker-compose exec django ./manage.py collectstatic --noinput
```

### :warning: Delete POSTGRESDB and MINIO :warning: 
```bash
# Begin in codabench root directory
cd codabench

# See data we are going to purge
ls var

# Purge data
sudo rm -r var/postgres/*
sudo rm -r var/minio/*

# Restart services and recreate database tables
docker-compose down
docker-compose up -d
docker-compose exec django ./manage.py migrate
```

# Shell Based Admin Features
If you're running your own codalab instance, there are many utility commands, and ways to access the application directly. Inside the `django` container (`docker-compose exec django bash`) you can use `python manage.py help` to display all available commands and a brief description. By far the most useful are `createsuperuser` and `shell/shell_plus`. 


# Django Admin interface

Once you are logged in an account with superuser privileges, you have access to the "Django Admin" interface:

<img width="443" alt="Capture d’écran 2023-01-25 à 15 19 14" src="https://user-images.githubusercontent.com/11784999/214587579-53b8f79c-dc51-4323-b48d-360dd7b5774f.png">

From this interface, you can manage user accounts and more.

### Edit announcement and news

In the Django admin interface, click on `Announcements` or `New posts`:

<img width="656" alt="Capture d’écran 2023-06-23 à 14 06 14" src="https://github.com/codalab/codabench/assets/11784999/de2a053f-c804-4c2a-a7ff-0df189c1d79c">

For announcement, only the first announcement is read by the front page. For news, all objects are read as separate news.
You can create and edit objects using the interface. Write the announcement and news using HTML to format the text, add links, and more:

<img width="626" alt="Capture d’écran 2023-06-23 à 14 08 19" src="https://github.com/codalab/codabench/assets/11784999/38c0d1ce-9b27-44bb-804b-c4eed55613df">


### Delete an user

Go to `Users`:

<img width="658" alt="Capture d’écran 2023-06-23 à 14 09 13" src="https://github.com/codalab/codabench/assets/11784999/47b45c3e-13ed-4870-a83d-a25338aeaa39">

Select it, select the `Delete selected users` action and click on `Go`:
 
<img width="444" alt="Capture d’écran 2023-06-23 à 14 09 52" src="https://github.com/codalab/codabench/assets/11784999/c0fdd7ff-0c46-4bae-b9e2-7d4e0b774ec2">



# RabbitMQ Management
The RabbitMQ management tool allows you to the status of various queues, virtual hosts, and jobs. By default you can access it at: `http://<your_codalab_instance>:15672/`. The username/password is your RabbitMQ env-var settings for username and password. The port is hard-set in `docker-compose` to 15672, but you can always change this if need be manually. For more information, see:
https://www.rabbitmq.com/management.html

# Flower Management
Flower is a web based tool for monitoring and administrating Celery clusters. By default you can access the Flower web portal at `http://<your_codalab_instance>:5555/`. The username/password is your Flower env-var settings for username and password. 5555 is the default port, and cannot be changed without editing the `docker-compose.yml`file.

For more information on flower, please visit:
https://flower.readthedocs.io/en/latest/

# Storage analytics
## The interface
The storage analytics page is accessible at [codalab-url/analytics/](https://www.codabench.org/analytics/) under the storage tab.

![image](https://github.com/codalab/codabench/assets/15732780/5107b308-b445-45a3-91d9-b1fbfb5a1ed9)

From this interface you will have access to various analytics data:
- A storage usage history chart
- A competitions focus storage evolution, distribution and table
- A users focus storage evolution, distribution and table

All of those data can be filtered by date range and resolution, and exported as CSVs.

The data displayed in those charts are only shaped from a background analysis that takes place every Sunday at 02:00 UTC time (value editable in the `src/settings/base.py`).

## The background task

The analytics task is a celery tasked named `analytics.tasks.create_storage_analytics_snapshot`.
What it does:
- It scans the database looking for file sizes that are not set or flagged in error
- Actually measures their size and saves it in the database
- Aggregate the storage space used by day and by Competition/User(for example everyday for the last year for each competition) by looking at the database file size fields
- For data related to the _Platform Administration_ it measures as well the database backup folder directly from the storage instance.
- Everything is saved as multiple snapshot in time in each Category table (i.g.: `UserStorageDataPoint`)
- This tasks also runs a database <-> storage inconsistency check and saves the results in a log file located in the the `logs/` folder

To manually start the task you can do the following:
- Start codabench `docker-compose up -d`
- Bash into the django container and start a python console:
```sh
docker-compose exec django ./manage.py shell_plus
```
- Manually start the task:
```python
from analytics.tasks import create_storage_analytics_snapshot
eager_results = create_storage_analytics_snapshot.apply_async()
```
  - If you check the logs (`docker-compose logs -f`) of the app you should see "Task create_storage_analytics_snapshot started" coming from the worker_site container
  - If you have to restart the task, don't worry it will only compute the size of the files that hasn't been computed yet.
- Once the task is over you should be able to see the results on the web page


# User Quota management
To increase the user quota:
- go the django admin page
- click user table
- select the user for whom you want to increase/decrease quota
- update the quota filed with required quota
![image](https://github.com/codalab/codabench/assets/13259262/90437955-e3bd-4912-ae5f-31230ad1c5a5)


# Codabench Statistics
You can create a CSV file with competitions statistics by following the steps below:

- Start codabench 
```
docker-compose up -d
```
- Bash into the django container and start a python console:
```sh
docker-compose exec django ./manage.py shell_plus
```
- Import and call the function:
```python
from competitions.statistics import create_codabench_statistics
create_codabench_statistics()
```
Note: the csv file is named `codabench_metadata.csv` and is generated in `statistics` folder