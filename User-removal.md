After upgrading from Codabench <1.16, you will need to perform a Django migration (#1715):

```bash
docker compose exec django ./manage.py migrate
```