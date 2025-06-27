# Austin Setup Notes June 26 2025

This chronicles my adventures in getting the Banzai pipeline running locally on Linux,
eventually with a fully passing test suite. Everything here was based on using commit [c940593f1ad387be1ca37578b48b1f9919142ae3](https://github.com/LCOGT/banzai/tree/c940593f1ad387be1ca37578b48b1f9919142ae3)

## K8S Or?

I will preface this with a disclaimer: I'm not a devops enjoyer.

Banzai includes helm charts, k8s config, docker-compose, and a bunch of other YAML all in
service of getting it spun up and running. I spent some hours attempting to get things going
with various combinations of helm, kind, minikube and who knows what else. Eventually I gave
up. Too many layers of indirection, I couldn't tell what was going on. So I reverted to the basics:
a text editor, a terminal and a python interpreter. That's not to say I shirked containers completely,
I am using them to run redis and rabbitmq.

## Required services.
Both redis/valkey and rabbitmq need to be running:

It's useful to have the rabbitmq management interface to inspect queues:

`docker run --name banzai-fits-exchange -p5672:5672 -p15672:15672 -d rabbitmq:3.7.9-management`

A standard redis needs to be running, you could probably share this with any other app:

`docker run --name redis -d -p6379:6379 redis/redis`

## Python Version and Dependencies.

As of this writing, Banzai requires **python 3.12** this is due to the module structure.
With the changes from [#416](https://github.com/LCOGT/banzai/pull/416) 3.13 also seems to work
fine.

Nothing special needed to install dependencies.

`uv venv --python 3.12 && uv sync` was sufficient to create a virtual environment and install
all dependencies.

## Environmental variables.

Thanks to the generous amount of YAML included in the repository, it wasn't that difficult to suss
out what env vars needed to be set. Here is my `.envrc` to be used with [direnv](https://direnv.net/)
which could probably pretty easily be converted into a .env file or similar. I've removed sensitive
values of which there aren't many.

```bash
test -d .venv || uv venv --python 3.12
source .venv/bin/activate
export DB_ADDRESS=sqlite:///test.db
export DATA_ROOT=~/Documents/lco/daydirs/archive/engineering/
export FITS_BROKER=localhost
export FITS_EXCHANGE=fits_files
export TASK_HOST=redis://localhost:6379/0
export BANZAI_WORKER_LOGLEVEL=debug
export CALIBRATE_PROPOSAL_ID=calibrate
export OBSERVATION_PORTAL_URL=http://internal-observation-portal.lco.gtn/api/observations/
export API_ROOT=https://archive-api.lco.global/
export OMP_NUM_THREADS=1
export OPENTSDB_PYTHON_METRICS_TEST_MODE=1
export CELERY_TASK_QUEUE_NAME=e2e_task_queue
export CELERY_LARGE_TASK_QUEUE_NAME=e2e_large_task_queue
export REFERENCE_CATALOG_URL=http://phot-catalog.lco.gtn/
export AUTH_TOKEN="ADD AUTH TOKEN HERE"
# export RETRY_DELAY=10
```

**AUTH_TOKEN** is the API key that is used to make requests to the Archive API.

**DATA_ROOT** is a new env var I added. So it won't work unless
[#418](https://github.com/LCOGT/banzai/pull/418) is merged. Otherwise your daydirs _need_ to
be located in /archive/engineering/


## Daydirs
Banzai requires a LCO style day-directory location to exist. By default this
is `/archive/engineering/` but see the note on **DATA_ROOT** from the previous
section if you'd like to place that data somewhere else.

## CUDA/ROCm (optional)
The cosmic ray detection uses pytorch, pytorch uses GPU hardware if available. The current version
in `pyproject.toml` was too old for my video card (RTX 5080) so those tests were failing. I was able
to upgrade the CUDA version using some uv-specific config:

```toml
[[tool.uv.index]]
name = "pytorch-cu128"
url = "https://download.pytorch.org/whl/cu128"
explicit = true

[tool.uv.sources]
torch = [
  { index = "pytorch-cu128", marker = "sys_platform == 'linux' or sys_platform == 'win32'" },
]
```
It should be possible to make torch use the CPU, but it'll be slower.

## Finally, running the tests.

With all that setup done, it should be possible to start up the banzai workers, listener, and run
the test suite.

I created a [justfile](https://just.systems/man/en/) for personal use. It's like a Makefile without
the baggage. You should be able to just copy and paste the commands:

```just
test:
    pytest banzai/tests/ -m "not e2e" -k "not test_cosmic"

e2e: purge
    rm test.db && uv run banzai_create_db && pytest banzai/tests/ -m "e2e"

purge:
    celery -A banzai purge -f -Q $CELERY_TASK_QUEUE_NAME && celery -A banzai purge -f -Q $CELERY_LARGE_TASK_QUEUE_NAME

worker:
    celery -A banzai worker -l debug -c4 --hostname celery-worker -Q $CELERY_TASK_QUEUE_NAME

worker_large:
    celery -A banzai worker -l debug -c4 --hostname large-celery-worker -Q $CELERY_LARGE_TASK_QUEUE_NAME

pipeline:
     uv run banzai_run_realtime_pipeline --fpack --db-address=sqlite:///test.db --broker-url=amqp://localhost:5672
```

1. Start the workers:

`just worker`

`just worker_large`

2. Start the listener:

`just listener`

3. Run the end to end tests:

`just e2e`

The end to end tests take a _long, long_ time due to how stacking calibration frames are created.
But if you see the worker output chugging along, and your computer starts to heat up the room you
are sitting in, I think that's a good indication that things are working. Eventually the tests
should finish. Eventually.
