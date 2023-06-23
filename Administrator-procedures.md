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
docker-compose exec django bash
python manage.py shell_plus --plain
>>> u = User.objects.get(username=<USERNAME>) # can also use email
>>> u.is_staff = True
>>> u.is_superuser = True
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





