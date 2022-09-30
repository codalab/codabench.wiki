# Overview:
Installing Codalb v2 should be relatively easy since you no longer have to worry about special ways to setup SSL or storage. We include default solutions that should handle that for most basic uses.

# Common Installation Steps

## Install Docker
Either:

a) Install docker via the install script: https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-convenience-script

b) Install manually following the steps at: https://docs.docker.com/install/

## Install Docker-Compose
https://docs.docker.com/compose/install/

## Clone Repository
Clone or download the v2 repository from:
https://github.com/codalab/competitions-v2

## Edit .env
When first starting out you will not have a .env file. Instead you'll copy `.env_sample` to the same directory as `.env`. 

```
cp .env_sample .env
```

Then edit the necessary settings inside. The most important are probably the database, storage, and Caddy/SSL settings.

#### For Mac

In `.env`, replace:
```
SUBMISSIONS_API_URL=http://localhost/api
[...]
AWS_S3_ENDPOINT_URL=http://localhost:9000/
```

by

```
SUBMISSIONS_API_URL=http://example.com/api
[...]
AWS_S3_ENDPOINT_URL=http://docker.for.mac.localhost:9000/
```

## Docker-Compose Up -D
Run `docker-compose up -d` to start any non-running containers for the project, and update any that are already running.

You should be able to verify it is running correctly by looking at the logs with `docker-compose logs -f` and by visting `localhost:80` (Depending on your configuration)

## Testing
To run automated tests for your local instance, get inside the Django constainer with `docker-compose exec django bash` then run `py.test` to start the automated tests.

# Advanced Configuration/Setup

## SSL
To enable SSL:

- If you already have a DNS for your server that is appropriate, in the .env simply set `DOMAIN_NAME` to your DNS. Remove any port designation like `:80`. This will have Caddy serve both HTTP and HTTPS.

## Storage
By default v2 uses a built-in minio container. Some users may want a different solution such as S3 or Azure. The configuration will vary slightly for each different type of storage.

For all possible supported storage solutions, see:
https://django-storages.readthedocs.io/en/latest/

## Remote Compute Workers
For setting up remote compute workers, please see this link to the wiki article on setting up compute workers:
[Compute Worker Nanagement](https://github.com/codalab/competitions-v2/wiki/Compute-Worker-Management---Setup)