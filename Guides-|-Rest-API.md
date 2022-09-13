# Rest API Guides

In TANGO, there is two types of container.
* A Main Container : Project Manager, which coordinates other containers start and stop to proceed workflow.
* One or More Member Containers: All containers except for Project Manager, which perform specific task in whole workflow.

## Main Container

As a whole workflow coordinator, Project Manager should expose following APIs for workflow participant containers reports its current status:

`status(from=<container_id>, status=<status>)`
where <status> is one of the following values:
* "running" : reports that container of `<container_id>` is running, reported at interval of`<hb_period>`
* "completed": reports that container of `<container_id>` finishes its task
* "fail": reports that container of `<container_id>` fails or stopped.


## Member Containers

All containers except for Project Manager should expose following APIs for Project Manager start/stop its workflow participant containers:

`start(project_id=<project_id>, user_id=<user_id>)`
* instructs the container to start its task.

`stop(project_id=<project_id>, user_id=<user_id>)`
* instructs the container to stop its task.
