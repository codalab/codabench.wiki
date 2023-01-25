# Administrator procedures

### Give superuser privileges to an user

```python
docker-compose exec django bash
python manage.py shell_plus
>>> u = User.objects.get(username=<USERNAME>) # can also use email
>>> u.is_staff = True
>>> u.is_superuser = True
>>> u.save()
```

### Django Admin interface

Once you are logged in an account with superuser privileges, you have access to the "Django Admin" interface:

<img width="443" alt="Capture d’écran 2023-01-25 à 15 19 14" src="https://user-images.githubusercontent.com/11784999/214587579-53b8f79c-dc51-4323-b48d-360dd7b5774f.png">

From this interface, you can manage user accounts and more.
