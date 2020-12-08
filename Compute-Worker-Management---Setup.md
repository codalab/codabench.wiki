# Overview
Compute workers are simply machines that are able to accept/send celery messages on the port used by the broker url you wish to connect to that have a compute worker image, or other software to receive submissions.

Steps:
 - Install Docker
 - Pull Compute Worker Image
 - Run the compute worker via Docker


## Install Docker
Either:

a) Install docker via the install script: https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-convenience-script

b) Install manually following the steps at: https://docs.docker.com/install/

## Pull Compute Worker Image
On the compute worker machine, run the following command in a shell:
```
docker pull codalab/competitions-v2-compute-worker
```

That will pull the latest image for the v2 worker. For specific versions see the docker hub page at:
https://hub.docker.com/r/codalab/competitions-v2-compute-worker/tags

## Run Compute Worker
Once the image is pulled, run the compute worker like so:
```
docker run \
    -v /var/run/docker.sock:/var/run/docker.sock \
    --env BROKER_URL=pyamqp://rabbit-user:rabbit-password@<codalab_host>:<rabbit_port>// \
    --name compute_worker \
    -d \
    --restart unless-stopped \
    --log-opt max-size=1m \
    --log-opt max-file=3 \
    codalab/competitions-v2-compute-worker
```

Make sure to replace `<codalab_host>` with the DNS/IP of your Codalab server, `<rabbit_port>` with the port you are using for rabbit. Usually you can just obtain the full broker URL from the queue management page and use that however.