# Rest API Guides

In TANGO, there is two types of container.
* A main container : `Project Manager`, which coordinates other containers start and stop to proceed workflow.
* One or more member containers: All containers except for `Project Manager`, which perform specific task in whole workflow.

Project Manager tracks all other member containers status, while member containers report theirs status with `status()` once `start()`/`stop()` is called.

## Main Container

As a whole workflow coordinator, Project Manager should expose following APIs for workflow participant containers reports its current status:

```python
status(from=<container_id>, status=<status>)
```

where `<status>` is one of the following values:
* "started" : report that container of `<container_id>` starts it task.
* "running" : reports that container of `<container_id>` is running, reported at interval of`<hb_period>`
* "completed": reports that container of `<container_id>` finishes its task
* "fail": reports that container of `<container_id>` fails or stopped.


## Member Containers

All containers except for Project Manager should expose following APIs for Project Manager start/stop its workflow participant containers:

```python
start(project_id=<project_id>, user_id=<user_id>, tb_interval=1000)
```
Project Manager calls `start()` in order to make the container to start its task.

```
stop(project_id=<project_id>, user_id=<user_id>)
```

Project Manager calls `stop()` in order to make the container to start its task.

