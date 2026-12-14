# service-yolo-cuda
![](https://img.shields.io/github/license/open-horizon-services/service-yolo-cuda)
![](https://img.shields.io/badge/architecture-arm64%2C%20amd64-green)
![](https://img.shields.io/github/contributors/open-horizon-services/service-yolo-cuda)

This is an Open Horizon service configuration to deploy a CUDA-accelerated YOLO object-detection container. The container builds [darknet](https://github.com/pjreddie/darknet) with GPU support, runs the detection code in `darknet.py` behind a small Flask REST API, and is intended to be used with a camera service (it declares a required `restcam` service in `service.json`) as part of the achatina visual-inference examples.

## Prerequisites

**Management Hub:** [Install the Open Horizon Management Hub](https://open-horizon.github.io/quick-start) or have access to an existing hub in order to publish this service and register your edge node.

**Edge Node:** An x86_64 machine with an NVIDIA GPU, or an arm64 machine with NVIDIA Jetson-class hardware, running Linux with Docker, the NVIDIA container runtime/driver stack matching the base images in the Dockerfiles (`nvidia/cuda:10.2-cudnn7-devel` for amd64 in `Dockerfile.amd64`, `nvcr.io/nvidia/l4t-base:r32.4.2` for arm64 in `Dockerfile.arm64`), and the Open Horizon agent (anax) installed and registered with a hub. Dockerfiles are only provided for amd64 and arm64; the Makefile `build` target intentionally does nothing on plain `arm`.

**Build note:** The `Makefile` was inherited from the achatina monorepo layout: it includes `../../checks.mk` and calls `../../helper -a` to detect the architecture. From a standalone clone of this repository, either build from a checkout that provides those files or invoke `docker build` directly with the appropriate Dockerfile for your architecture.

## Installation

Clone this repository and enter the folder:

``` shell
git clone https://github.com/open-horizon-services/service-yolo-cuda.git
cd service-yolo-cuda
```

Set `DOCKER_HUB_ID` in the Makefile (or the environment) to your DockerHub ID, then build the container for your architecture:

``` shell
make build
```

This builds `$(DOCKER_HUB_ID)/cuda_$(ARCH):1.1.0` from `Dockerfile.amd64` or `Dockerfile.arm64` (service name `cuda`, version `1.1.0` in the Makefile). Optionally push it with `docker push` so the edge node can pull it.

To publish to a hub, run `make publish-service` (publishes `service.json`, which requires the `restcam` service) and `make publish-pattern` (publishes `pattern.json`), then `make agent-run` to register a node with the pattern and `make agent-stop` to unregister.

## Usage

Run the container locally for a test:

``` shell
make run
```

`make run` joins the `mqtt-net` and `cam-net` Docker networks (creating them if needed) and publishes the detection API on `127.0.0.1:5252` (host port 5252 to container port 80, as also declared in `service.json`). The container serves `GET /detect` (see `darknet.py`); for example, against a running restcam service:

``` shell
curl "http://localhost:5252/detect?kind=json&url=http%3A%2F%2Frestcam"
```

Useful query parameters include `kind` (`json`, `jpg` or `html`), `url` (the camera image URL to fetch), `thresh` (detection confidence threshold, default 0.5), `nms` and `hierthresh`. The JSON response includes the detected entities, timings and a base64-encoded annotated image. On amd64 the container starts darknet with `yolov3.cfg`/`yolov3.weights`; on arm64 it uses the tiny model (`yolov3-tiny`), as shown in the Dockerfiles.

To use your own detection model, replace the weights/config downloaded in the Dockerfile (YOLOv3 on amd64, YOLOv3-tiny on arm64) and adjust the `CMD` line at the end of the Dockerfile accordingly, then rebuild.

## Advanced details

### All Makefile targets

* `build` - build the container for the detected architecture
* `run` - manually run the container locally as a test
* `dev` - manually run locally and connect to a terminal in the container
* `stop` - halt a locally-run container
* `clean` - remove the container image and stop the container
* `publish-service` - Publish the service definition file to the hub in your organization
* `publish-pattern` - Publish the pattern definition file to the hub in your organization
* `agent-run` - register your agent with the hub using the pattern
* `agent-stop` - unregister your agent with the hub, halting all agreements and stopping containers

### Authors

See [MAINTAINERS.md](MAINTAINERS.md).