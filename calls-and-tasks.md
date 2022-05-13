# Calls and tasks

In the `cu` we use a concept of a `call` and a `task`.

`task` is an individual task, a computation unit that is executed on a machine. `@task` decorator is used to turn a python function into a task. It is assumed, that the corresponding python function has **no side effects**, i.e. for the same input arguments, function will produce the same result. All tasks should be placed in a file named `tasks.py`.

`call` is a special function, that generates a queue of tasks. The queue is made using `celery.chain` (sequential tasks) and `celery.group` (parallel tasks). All calls should be placed in a file named `calls.py`.

A `cu` distributed service have the following structure
```
project
├── project
│   ├── calls.py
│   ├── __init__.py
│   └── tasks.py
├── README.md
├── requirements.txt
└── setup.py
```

__the project has to be installable with pip install [-e] .__

__put an example of a service in a separate git repository__

## `@task` decorator

`@task` decorator turns a python function into a task. For example,
```
from cu import task

@task(return_type='msgpack')
def sum(a, b):
    return a + b
```

`@task` serves several purposes:
 * registers a function as a celery task
 * ensures that only one instance of the task is running at a time
 * handles exceptions, and restarts a task on specific exceptions
 * caches serialised results in a distributed storage
 * obtain locally any remote data
 * serialise and deserialise obtained remote data

See more in `?cu.task`.

## `@call` decorator

`@call` decorator is applied to functions that generate a queue of
tasks. For example,
```
from cu import call

from project.tasks import sum

@call()
def do_sum(a, b, c):
    """Compute sum of three arguments

    :a,b,c: three arguments

    """
    return sum.signature(kwargs = {'a':a,'b':b}) | sum.signature(kwargs = {'b':c})
```

In this example a chain of two tasks is generated. Firstly, on one
worker a task is executed resulting in `a+b`. Then, the result of the
first task is passed to (possibly) other worker and a task is executed
resulting in `(a+b)+c`.

`@call` decorator
 - handles exceptions occurring during the tasks queue generation
 - caches resulting queues (in some applications generating task queue
   can be long)
 - generates help pages for the calls via api

`@call` decorator
 * handles exceptions occurring during the tasks queue generation
 * caches resulting queues (in some applications generating task queue
   can be long)
 * generates help pages for the calls via api


All calls are treated as a tasks (as they can be long as well).

In order to cache the queue it is serialised using json and stored in
a shared storage.

To generate help, either arguments of `@call` is used, or the pages
are generated from the formatted doc string.

## Combining tasks together

The main limitation in a way tasks combined together into a task tree
comes from `celery` itself. Tree tasks are created using either the
`celery.chain` or the `celery.group`.

The result of a task in `celery.chain` is passed as the first argument
to the next task in the chain. For example,
```
celery.group([task1.s(), task2.s(), task3.s()]) | task4.s()
```
`task4` received as its first argument a list with 3 elements.

It is possible to use immutable signatures
`task.signature(immutable=True)`, which ignores any incoming
arguments.

## Exception handling

Both `@call` and `@task` decorators accept `autoretry_for` argument,
where a user can specify a list of exceptions that will cause a task
to be retried.

Strictly speaking, `@call` is not a celery task, however, when
executed via a webserver it is executed as such (see
`cu.webserver.tasks.generate_task_queue` and
`cu.webserver.utils.call_method`)

`@task` also accepts other arguments influencing the retry of tasks:
`max_retries`, `retry_backoff`, `retry_backoff_max`, `retry_jitter`
(see `cu.utils.addretry`).

## Default arguments and argument types

It is assumed that all arguments are json-serialiable.

## Serialisation and deserialisation

If `cache=True`, `@task` caches results in a distributed storage. `cu`
supports several serialisation methods: `json`, `msgpack`, `pickle`.

`return_type` argument of the `@task` instructs how to serialise the
returned value of a function.

## calls and tasks versioning

minage stuff
