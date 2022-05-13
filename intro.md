# Introduction

The `cu` provides a way to create distributed services. We use the [celery](https://github.com/celery/celery) queue management system, hence the name of our tool.

`cu` package turns any python code into a distributed web service. It allows organising functions into a tree of tasks, where the task results are cached in shared storage. `cu` can be used to run a single or multiple independent applications sharing the same hardware resources.

It is important to note, that `cu` tasks are designed with an assumption that corresponding function have no side effects. Practically, this means that function execution with same arguments will lead to the same results. This assumption lie in the basis of the tasks caching mechanism (see more in [[Calls and tasks|calls-and-tasks]]).

`cu` can be run on top of a virtual private network that joins machines from different network spaces. In our applications, we use [innernet](https://github.com/tonarino/innernet) for generating such networks.

The design of `cu` introduces some overhead on computations (see [[Caveats|caveats]]). Those costs should be taken into consideration when designing tasks and calls.

## Motivation

`cu` is a package motivated by a practical need.

Our research centre has different computation resources: various HPC systems, cloud instances, and some computers lying around. At the same time, we have many tools that would be nice to run in an orchestrated fashion on the available hardware.

Our tools and programs are diverse and not designed to be run in a distributed environment.

Hence, we needed a tool that would allow us to quickly turn any existing code into something that runs in an orchestrated way on many machines.
