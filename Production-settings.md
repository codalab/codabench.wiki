# Disabling docker containers on prod

To override settings on your production server, create a `docker-compose.override.yml` in the `competitions-v2` source directory.

Add this to your `docker-compose.override.yml`:

```
version: '3.4'
services:
  compute_worker:
    command: "/bin/true"
  minio:
    command: "/bin/true"
  createbuckets:
    command: "/bin/true"
```

This forces the worker to close instantly instead of running on the web host.