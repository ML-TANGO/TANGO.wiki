# TANGO Containers Port Map

As of 08 Sep. 2022, TANGO containers use ports as follows:

|Container Name | Role | Docker Host Port | Detailed Port Map | Maintainer |
|---------------|------|------------------|-------------------|------------|
| web  | Project Manager | 8085 | 0.0.0.0:8085->8085/tcp,<br>:::8085->8085/tcp | Tesla Systems, ETRI |
| db | PostgreSQL DB for Project Manager | None | 5432/tcp | Tesla Systems |
| labelling | Dataset Labelling | 8086 |0.0.0.0:8086->80/tcp,<br>:::8086->80/tcp | Weda Co. |
| mariadb | Maria DB for Dataset Labelling | 3306 | 0.0.0.0:3306->3306/tcp,<br> :::3306->3306/tcp | Weda Co. |
| vis2code  | NN Model Visualization | 8091 |0.0.0.0:8091->8091/tcp, <br>:::8091->8091/tcp | HongIk University |
| -  | Backbone NAS | 8087 | - | Chung-Ang University |
| -  | Neck NAS | 8088 | - | Korea University |
| -  | Neck NAS | 8089 | - | ETRI |
| -  | Code Gen | 8888 | - | ETRI |
| target_image_build | Image (for target deployment) Builder  | 8088 | 0.0.0.0:8088->8088/tcp,<br> :::8088->8088/tcp  | ETRI |
| - | Docker Deploy | 8890 | - | Lablup Co. |
| target_deploy | On Device Deploy  | 8891 | - | ETRI |

* Jupyter NB will use 8890 port