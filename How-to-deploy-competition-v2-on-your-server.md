## Overview

This document focuses on how to deploy the current project to the local machine or server you are on.

## Pull competition-v2 dev branch code locally

You need to complete the following steps

- generate ssh keys in your machine.
- put the ssh key into the github account.
- cloning code locally.
    - git clone [https://github.com/codalab/competitions-v2.git](https://github.com/codalab/competitions-v2.git)

## Installing docker and common docker commands

- `sudo snap install docker` : installing docker on ubuntu
- `sudo docker-compose up -d` : start the docker-compose service
- `sudo docker-compose ps -a` ： checkout docker-compose service status
- `sudo docker-compose down --volumes` : stop the docker-compose service
- `sudo docker logs -f competitions-v2_django_1` : checkout django container logs in the docker-compose service
- `sudo docker logs -f competitions-v2_site_worker_1` :  checkout site-worker container logs in the docker-compose service
- `sudo docker logs -f competitions-v2_compute_worker_1` ： checkout compute-worker container logs in the docker-compose service
- `sudo docker logs -f competitions-v2_minio_1` : checkout minio container logs in the docker-compose service
- `sudo docker-compose exec django ./manage.py migrate` : create the required tables in the database
- `sudo docker-compose exec django ./manage.py generate_data` : generate mock data
- `sudo docker-compose exec django ./manage.py collectstatic --noinput` : generate the required static resource files

## Modify .env file configuration

- go to the folder where competition-v2 is located
- `cp .env_sample .env` ：generate an .env file to set the environment variables required by the service
- get the ip address of the local machine
    - The following commands will get you the private IP address of your interfaces:
        - `ifconfig -a.`
        - **`ip** addr (**ip** a)`
        - `hostname -I | awk '{print $1}'`
        - `nmcli -p device show.`
- replace the value of ip address in the following environment variable to the ip address of your server
    - `SUBMISSIONS_API_URL`
    - `RABBITMQ_HOST`
    - `AWS_S3_ENDPOINT_URL`
    - notice: If you are deploying on an azure machine, then AWS_S3_ENDPOINT_URL needs to be set to an ip address that is accessible on the external network

## Open Access Permissions for following port number

If you are deploying on a linux server, which usually has a firewall, you need to open access permissions to the following port numbers

- `5672`: rabbit mq port
- `8000`: django port
- `9000`: minio port

## Modify django-related configuration

- go to the folder where competition-v2 is located
- Go to the settings directory and modify `[base.py](http://base.py)` file
    - `cd src/settings/`
    - `vi base.py`
- Change the value of `DEBUG` to `True`
    - `DEBUG = os.environ.get("DEBUG", True)`
    - notice: If not set to true, then you will not be able to load to the static resource file
- Comment out the following code

    ![image](https://user-images.githubusercontent.com/50364579/112937133-b59cc880-9159-11eb-8bc8-06a11e63b293.png)
## Start Service

- execute command `sudo docker-compose up -d`
- Check if the service is started properly `sudo docker-compose ps -a`

```bash
Name                            Command                 State                                 Ports                            
---------------------------------------------------------------------------------------------------------------------------------------------
competitions-v2_builder_1          docker-entrypoint.sh /bin/ ...   Up                                                                       
competitions-v2_caddy_1            /bin/parent caddy --conf / ...   Up           2015/tcp, 0.0.0.0:443->443/tcp, 0.0.0.0:80->80/tcp          
competitions-v2_compute_worker_1   bash -c watchmedo auto-res ...   Up                                                                       
competitions-v2_createbuckets_1    /bin/sh -c  set -x while ! ...   Exit 0                                                                   
competitions-v2_db_1               docker-entrypoint.sh postgres    Up           0.0.0.0:5432->5432/tcp                                      
competitions-v2_django_1           bash -c cd /app/src && wat ...   Up           0.0.0.0:8000->8000/tcp                                      
competitions-v2_flower_1           flower                           Restarting                                                               
competitions-v2_minio_1            /usr/bin/docker-entrypoint ...   Up           0.0.0.0:9000->9000/tcp                                      
competitions-v2_rabbit_1           docker-entrypoint.sh rabbi ...   Up           15671/tcp, 0.0.0.0:15672->15672/tcp, 25672/tcp, 4369/tcp,   
                                                                                 5671/tcp, 0.0.0.0:5672->5672/tcp                            
competitions-v2_redis_1            docker-entrypoint.sh redis ...   Up           0.0.0.0:6379->6379/tcp                                      
competitions-v2_site_worker_1      bash -c watchmedo auto-res ...   Up
```

- create the required tables in the database: `sudo docker-compose exec django ./manage.py migrate`
- generate the required static resource files: `sudo docker-compose exec django ./manage.py collectstatic --noinput`

## Checkout the log of the specified container

The following commands can help you debug

- `sudo docker logs -f competitions-v2_django_1` : checkout django container logs in the docker-compose service
- `sudo docker logs -f competitions-v2_site_worker_1` :  checkout site-worker container logs in the docker-compose service
- `sudo docker logs -f competitions-v2_compute_worker_1` ： checkout compute-worker container logs in the docker-compose service
- `sudo docker logs -f competitions-v2_minio_1` : checkout minio container logs in the docker-compose service

## Stop Service

- execute command `sudo docker-compose down --volumes`