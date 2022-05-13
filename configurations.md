# Configurations

Distributed service comes with a bunch of configurations. In
`cu` all of them are combined in one file.

In order to generate a configuration file template, call
```
> cu configs
.../data/configs/cu.conf
.../Dockerfile
.../data/configs/logrotate.conf
...
```

This also creates a template for the docker and logrotate configuration files. If some file exists, a new file is created with `*.confnew` suffix.  Use `vimdiff` or similar tool to revise changes from `*.conf.confnew` -> `*.conf` files. The `.confnew` files will be overwritten by new versions, so do not store changes there!

A user may remove entries in the configuration file, if the default values are acceptable.

The `cu.conf` is split into different sections. Some of those sections and their content are described below.

Note, all entries should be json-serialisable strings. For instance, `'` quotes will not work, and `"` quotes should be used.

## `[app]`

```
[app]
# list of regex strings
#
#     those strings are matched to allow modules to be called from the
#     webserver
allowed_imports = ["cu.*"]
# list of packages that workers autodiscover
autodiscover = ["cu","cu_test"]
```

The `allowed_imports` is only relevant if the node runs a webserver. Here a regular expressions can be used to allow only certain methods to be imported. If the method is not allowed the following error will occur:
```
> curl localhost:8123/api/help/math/cos | jq -r .results.error
RuntimeError: math.cos does match to the allowed imports!
```

See more on the webserver requests in [[Web API|webserver]].

In order for a worker to register tasks, specify submodule paths in the `autodiscover` list. The specified submodule must contain `tasks.py` file. Here, a worker can be made specialised to process specific tasks. Another way to specialise workers for specific tasks is via assigning queue to specific group of tasks, and specify `queues` option in the `[worker]` section.

## `[broker]`

```
[broker]
# name of the broker to use.
#
#     allowed names so far: redis
name = redis
# ip address of the redis broker service
url = localhost
# port of the redis broker
port = 6379
# which db to use. should be a number between 0 and 15
db = 1
# expiration time (in seconds) for stored task results
#
#     this just ensures that dangling items disapper with time and do
#     not clobber the memory.
result_expires = 7200
```

In the `[broker]` section the most important configuration is the `url`. Specify here an `ip` address, where **any service** can reach the broker. See [[networking|networking]] for more info on networking configuration. If you use ssh port forwarding, use `url = localhost` and specify the port where broker service is forwarded.

## `[worker]`

```
[worker]
# maximum number of workers on node
#
#     note workers are autoscale down to 0, when not used
#
workers = 2
# comma separated list of queues
#
#     leave the 'celery' queue, if you want to receive tasks that have
#     no 'queue' specification
#
#     using queues one can make tasks to be executed on workers with
#     specific hardware
queues = celery
# maximum amount of resident memory (in kib)
#
#     if the worker consumes more than this limit, it is being replaced
#     after child process is done. this helps to prevent memory leaks
#     caused by children
max_memory = 2097152
```

In the `[worker]` one may define specialisation of the worker, by specifying comma separated `queues`. A `@task` parameter `queue` needs to be set, such that this task ends up with a worker with the specified queue (see [|]). Alternative way to specialise worker is via the `autodiscover` parameter in the `[app]` section.

## `[localcache]`

```
[localcache]
# path where local data is stored
#
#     the path is relative to the git root.
#
path = data/results_cache
# maximum size of local cache in gb
#
#     local cache implement least-recently-used (lru) eviction policy.
#
limit = 10
```

It is guaranteed, that the local cache will occupy not more than `limit` amount of GB, plus a little bit overhead consisting of the `localcache` related database. For keeping track of the stored files we use the [diskcache](https://github.com/grantjenks/python-diskcache/) tool, which uses SQLite backend. Hence, `localcache` should not be used on top of NFS (see [diskcache caveats](https://grantjenks.com/docs/diskcache/tutorial.html#caveats)).

## `[remotestorage]`

```
[remotestorage]
# specify which remotes storage to use
#
#     'localmount_' indicates a local directory.  for that a
#     configuration section should exists that contains directories
#     location. for instance, for 'localmount_dir1' a key 'dir1' in
#     'localmount_' should exist specifying location of the directory.
#
#     each 'localmount_' storage directory should contain a file
#     'localio.sanity'. this file is used to verify, that some node
#     didn't lose its storage.
#
#     this configuration is read by the process, when one is looking for
#     a file in a remote storage.
#
#     other remote storage are yet to be implemented.
use_remotes = ["localmount_"]
# default remote storage to use
default = localmount_dir

[localmount_]
# path for 'localmount_dir' remote storage
dir = /mnt/test

[docker]
# a list of mounts
#
#     for instance,
#     ["/mnt/dir1:/data/dir1","/mnt/dir2","data"]
#
#     where
#       - /mnt/dir1 is a local path, and
#         /data/dir1 is a path in the docker container
#       - /mnt/dir2 will be mounted at /mnt/dir2 inside docker
#
#       - absolute path "data" will be resolved relative to the git root
#         directory of the project on host, and /code directory inside
#         the container
#
#     set "." to mount the git root directly. this is useful for
#     debugging, without docker image rebuild.
mounts = ["/mnt/test"]
```

It is possible to use multiple remote storage. Each worker can use its own `default` storage, that is used to cache results of the task. The remote storage location can be configured also in the `remotetype` argument of the `@task`

Currently, only the so-called `localmount_` storage is implemented. The mount point location from the point of view of the task have to be specified in the `[localmount_]` section. If services are run within docker containers, the corresponding mount maps are to be specified in the `mounts` argument of the `[docker]` section.

In the example above, the storage is assumed to be mounted at `/mnt/test` in the host, and a directory with the same name is created within a running docker container.

## `[webserver]`

```
[webserver]
# ip address for a webserver to listen requests to
host = 0.0.0.0
# port for a webserver to listen requests to
port = 8123
# number of workers for a webserver
workers = 2
# maximum number of requests before webserver gives up
max_requests = 100
# timeout for a webserver request
timeout = 20
# directory where uploads are stored
#
#     the directory is resolved relative to
#     configs['localcache']['path']
uploads_dir = uploads
```

The `host` and `port` are only relevant if the webserver is run without a docker container.

The `workers` specify number of workers that process web requests. Although it may be application dependent, but `cu` is generally designed to run all time consuming tasks using its `workers`. The only thing that happens on the webserver is the data exchange and deserialistion.

`timeout` specifies amount of time a worker waits for the result to be produced, before giving up.

## `[logging]`

```
[logging]
# path for storing logs
path = data/logs
# level of log messages
level = DEBUG
# logrotate.conf file path
#
#     logrotate is called from the git root directory
logrotate = data/configs/logrotate.conf
```

The `logrotate` is only happens on server restart. Default configuration prunes everything that is located in the default logs directory.

## `[docker]`

```
[docker]
# name of the docker images
name = cu
# a list of docker registries
#
#     for example,
#     ["localhost:5000", "e.sovetkin"]
#     where "localhost:5000" indicates a locally run docker registry,
#     and "e.sovetkin" resolves to a dockerhub one.
#
#     the first registry is a special one, as it is used as the default
#     to pull images from. other registries are a backup
registry = []
# a list of mounts
#
#     for instance,
#     ["/mnt/dir1:/data/dir1","/mnt/dir2","data"]
#
#     where
#       - /mnt/dir1 is a local path, and
#         /data/dir1 is a path in the docker container
#       - /mnt/dir2 will be mounted at /mnt/dir2 inside docker
#
#       - absolute path "data" will be resolved relative to the git root
#         directory of the project on host, and /code directory inside
#         the container
#
#     set "." to mount the git root directly. this is useful for
#     debugging, without docker image rebuild.
mounts = ["/mnt/test", "."]
# a dictionary specifying where docker
#     should redirect different services.
#
#     <service name>: [<network interface>:<port>]
#
#     '-' network interace indicates all interfaces
#
#     be careful, as generic network interface may result in conflic
#     with specific network interfaces
ports = {"flower": ["docker0:5555", "-:8124"], "broker": ["docker0:6379"], "webserver": ["-:8123"]}
# number of older images to keep locally
prunekeep = 2
# percentage of memory allowed to use by docker
maxmemory = 0.7
# path to the dockerfile
dockerfile = Dockerfile
```

Use `registry = []` to run locally build Docker images. If a registry is specified, the image will be pulled from the first specified registry. Other registries are used only by the node that builds and pushes images as a backup.

Use `"."` mount option to mount the current application directory code directly. This allows to quickly restart the service with the altered code, without a need to rebuild the docker image.

## `[ssh]`

```
[ssh]
# a dictionary of ssh host and instructions what to run there
#
#     for example,
#     {"host1": {"path": "app-name",
#                "services": ["worker","webserver","flower","broker"]},
#      "host2": {"path": "dir2/app-name",
#                "services": ["worker"]}}
#
#
hosts = {}
# dictionary of "hosts":"autossh arguments"
#
#     for example,
#     {"host1": "-l 6379:localhost:6379"}
#     will forward the redis port from host1 to the localhost:6379
#
forwards = {}
# a list of hosts and mounts for sshfs
#
#     for example
#     [("host1:/data/source","/data/destination")]
#
mounts = []
```

All the mentioned hosts have to be configured in the machine `.ssh/configs`.

## Internal and external services

The distributed services can be categorised into `internal` and
`external` services. For example, a `broker` is an internal service,
whereas `webserver` is an external service.

The separation of those services happens on the level of docker port
forwarding, where a user may configure per service, to which network a
service should be bound to.

```
[docker]
...
# a dictionary specifying where docker
#     should redirect different services.
#
#     <service name>: [<network interface>:<port>]
#
#     '-' network interace indicates all interfaces
#
#     be careful, as generic network interface may result in conflic
#     with specific network interfaces
ports = {"flower": ["docker0:5555", "-:55555"], "broker": ["docker0:6379"], "webserver": ["-:8123"]}
```

For example, one may make a virtual private network interface, where
all internal service are bound to, and the `webserver` can be exposed
to a "public" network interface.


## Task results

Typical brokers (like `redis`, `memcached`) do not handle well
exchange of large task result data.

Hence, instead the results of tasks are treated as files that can be
shared with the help of shared storage.

There is a logical separation between shared remote storage, and local
storage of each node.
