# Dependencies

`cu` consists of a python package and bash scripts.

To install a particular tag/branch from git, say
```
git clone -b <tag/branch> https://github.com/esovetkin/celery-utils.git
cd celery-utils
pip install [-e] .
```

The following external programs are required to run the scripts: `jq`, `git`, `ip`, `hostname`, `grep`, `awk`, `cut`, `docker`. When some script misses some executable, it will complain so.

To run the `celery flower`, one also requires `python3-gdbm`.

# Docker

```
cu configs
```
the command generates a template for a configuration file and the Dockerfile.

Default is based on the ubuntu image, and it installs all the necessary dependencies required for webserver, broker.
