# Disabling docker containers on prod

To override settings on your production server, create a `docker-compose.override.yml` in the `codabench` root directory.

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
  builder:
    command: "/bin/true"
    restart: "no"
```

This forces the worker to close instantly instead of running on the web host.