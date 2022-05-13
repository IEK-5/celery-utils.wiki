# Single python package

?calls are not necessary

```
├── cu_test
│   ├── calls.py
│   ├── __init__.py
│   ├── submodule1
│   │   ├── calls.py
│   │   ├── __init__.py
│   │   └── tasks.py
│   └── tasks.py
├── Dockerfile
├── README.md
├── requirements.txt
└── setup.py
```

## Setting up configurations

To generate template configurations, say
```
> cu configs
.../data/configs/cu.conf
.../Dockerfile
.../data/configs/logrotate.conf
...
```

Running `cu configs` again does not overwrite existing files, but
creates and overwrite files with suffix `.confnew`:
```
> cu configs
.../data/configs/cu.conf.confnew
.../Dockerfile.confnew
.../data/configs/logrotate.conf.confnew
...
```

Use `vimdiff` or similar tool to merge changes from `*.conf.confnew`
-> `*.conf` files.

`cu.conf` contains configurations related to the app and run services.

## Building docker image

```
cu rebuild
```

Use `-d` flag to inspect what actions are performed.

```
cu rebuild --no-cache
```

## Starting services

```
cu restart -s webserver -s worker -s flower -s broker
```
