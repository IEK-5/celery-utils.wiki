# Storage

The storage consists of a local and remote parts.

* Remote storage is accessible to all nodes. Different types of remote
  storage can be used, with the following requirements:
        - able to download, upload, create a 'hardlink'
        - access/modify timestamp

  When a specific machine requires a file, it downloads it to a local
  cache (see `get_args_locally` of `@task` and `@call`). The result of
  a task is uploaded to a remote storage.

  By default, `celery_utils` implements `localmount` remote storage,
  where one can specify any locally mounted directory (for example,
  with nfs or sshfs).

* Local storage for each machine has a limited size and implements
  the LRU (least-recently used) eviction strategy.

  From the point of view of the function decorated with `@task` or
  `@call` all files are located locally. It is a job for those
  decorators to obtain necessary data, for the task execution.

## Remote storage path

The remote storage path have the following structure:
```
<remote_storage_name>:/<serialisation>/<path>
```

The `remote_strorage_name` is corresponds to the storage configured in
the configuration file.

The `serialisation` __hints__ on how the file is serialised. It is
determined at compile time for each task (via `return_type` argument
of `task`). Hence, when `return_type` for a task is changed, the
already cached results may have wrong `serialisation` hints.

If deserialisation with the provided hint fails, other methods are
attempted. When all exhausted an exception is raised.

The `path` is determined by the tasks and its arguments. The tasks
cache is placed in a structured directory tree. For instance,

The result of the task in `app.submodule1.tasks.task1` will be placed
in:
`data/results_cache/app/submodule1/tasks/task1/58387a0cd37fd06ded53a70303dbf676`

## Minage

## Storage pruning
