Follow these steps to install podman-enabled compute worker

### Clone Codabench Repository
```
git clone https://github.com/codalab/codabench.git
```

### Go to the root codabench directory
```
cd codabench
```

### Install Podman
```
brew install podman
```

### Init Podman machine
```
podman machine init
```

### Start Podman machine
```
podamn machine start
```

### Build a container using the Podman Containerfile script
```
podman build -f Containerfile.compute_worker_podman -t codabench_compute_worker_podman
```

### Run and Connect to Codabench instance using a BROKER_URL
```
podman run -d --security-opt label=disable --device /dev/fuse --user worker -e CONTAINER_ENGINE_EXECUTABLE=podman -e BROKER_URL=<Codabench Broker URL> codabench_compute_worker_podman
```
replace `<Codabench Broker URL>` with your `BROKER_URL`