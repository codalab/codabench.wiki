# Disabling docker containers on prod

To override settings on your production server, create a `docker-compose.override.yml` in the `codabench` root directory.
If on your production server, you are using remote MinIO or another cloud storage provider then you don't need **minio** container.
If you have already buckets available for your s3 storage, you don't need **createbuckets** container.
Therefore you should disable minio and createbuckets containers.

Add this to your `docker-compose.override.yml`:

```
version: '3.4'
services:
  compute_worker:
    command: "/bin/true"
  minio:
    restart: "no"
    command: "/bin/true"
  createbuckets:
    entrypoint: "/bin/true"
    restart: "no"
    depends_on:
      minio:
        condition: service_started
```

This forces the worker to close instantly instead of running on the web host.