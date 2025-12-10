# The wiki has moved ! 
# This wiki is no longer maintained. Please go to the new link for an updated wiki : [https://docs.codabench.org](https://docs.codabench.org)


### Upgrade Codabench

```sh
cd codabench
git pull
docker compose build && docker compose up -d
docker compose exec django ./manage.py migrate
docker compose exec django ./manage.py collectstatic --noinput
```

### Manual interventions

You can find here various manual intervention needed depending on which version you are upgrading from:

- [Upgrade RabbitMQ](https://github.com/codalab/codabench/wiki/Upgrade-RabbitMQ) (version < 1.0.0)
- [Create new logos for each competition](https://github.com/codalab/codabench/wiki/Create-new-logos-for-each-competition) (version < 1.4.1)
- [Worker Docker Image manual update](https://github.com/codalab/codabench/wiki/Worker-Docker-Image-manual-update) (version < 1.3.1)
- [Add line into `.env` for default queue worker duration](https://github.com/codalab/codabench/wiki/Add-line-into-%60.env%60-for-default-queue-worker-duration) (version < 1.7.0)
- [Uncomment a line in your `.env` file](https://github.com/codalab/codabench/wiki/Uncomment-a-line-in-your-%60.env%60-file) (version < 1.8.0)
- [Rebuilding all docker images](https://github.com/codalab/codabench/wiki/Rebuilding-all-docker-images) (version < 1.9.2)
- [Move the last storage_inconsistency files from logs folder to var logs folder](https://github.com/codalab/codabench/wiki/Move-the-last-storage_inconsistency-files-from--logs-folder-to--var-logs--folder) (version < 1.12.0)
- [Submissions and Participants Counts](https://github.com/codalab/codabench/wiki/Submissions-and-Participants-Counts) (version < 1.14.0)
- [Homepage counters](https://github.com/codalab/codabench/wiki/Homepage-Counters) (version < 1.15.0)
- [User removal](https://github.com/codalab/codabench/wiki/User-removal) (version < 1.17.0)
- [Database size Fix](https://github.com/codalab/codabench/wiki/Database-size-fixes) (version < 1.18.0)