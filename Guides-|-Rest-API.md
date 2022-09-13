# Rest API Guides

In TANGO, there is two types of container.
* A Main Container : Project Manager, which coordinates other containers start and stop to proceed workflow.
* One or More Member Containers: All containers except for Project Manager, which perform specific task in whole workflow.

## Main Container

As a whole workflow coordinator, Project Manager should expose following APIs for workflow participant containers reports its current status:

* `started(project_id=<project_id>, user_id=<user_id>, from=<container_id>)`
* `heartbeat(project_id=<project_id>, user_id=<user_id>, from=<container_id>)`
* `stopped(project_id=<project_id>, user_id=<user_id>, from=<container_id>)`
* `completed(project_id=<project_id>, user_id=<user_id>, from=<container_id>)`


## Member Containers

All containers except for Project Manager should expose following APIs for Project Manager start/stop its workflow participant containers:
* `start(project_id=<project_id>, user_id=<user_id>)`
* `stop(project_id=<project_id>, user_id=<user_id>)`
