# Administrator procedures

### Add an user as staff

```python
docker-compose exec django bash
python manage.py shell_plus
>>> u = User.objects.get(username=<USERNAME>) # can also use email
>>> u.is_staff = True
>>> u.save()
```
