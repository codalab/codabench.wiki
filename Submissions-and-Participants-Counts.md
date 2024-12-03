After upgrading from Codabench <1.14, you will need to follow these steps to compute the submissions and participants counts on the competition pages. See [this](https://github.com/codalab/codabench/pull/1669) for more information

**1. Migration**
```sh
docker compose exec django ./manage.py migrate
```

**2. Update counts for all competitions**

Bash into django console
```
docker compose exec django ./manage.py shell_plus
```

Import and call the function
```python
from competitions.submission_participant_counts import compute_submissions_participants_counts
compute_submissions_participants_counts()
```