# Services

`celery_utils`'s distributed service consists of a series of services:

* `broker` service (we use `redis`) is used for short messages exchange. A message can contain either a task specification or task result.
* `worker` service that executes tasks.
* `flower` service is a web interface to monitor the tasks queue
* `webserver` service provides web api to call tasks and query help

Furthermore, [docker `registry` service](https://docs.docker.com/registry/) can be used to operate with docker images.

## What does `celery-utils` implements?

`celery_utils` aims to abstract away details related to the distributed computation implementation. In particular, it implements
* implementation of remote [[storage|storage]] solutions
* building/syncing/rotating docker images
* call/task concept (see [])
* generic webserver for executing calls
* generating help pages for the webserver API
* handling exceptions defined by applications
* rotating logs
* rotating storage
* running flower
* ensures no duplicated tasks are running
* restart services locally and via ssh
