# TANGO Containers Port Map

As of 08 Sep. 2022, TANGO containers use ports as follows:

|Container Name | Role | Docker Host Port | Detailed Port Map | Maintainer |
|---------------|------|------------------|-------------------|------------|
| web  | Project Manager | 8085 | 0.0.0.0:8085->8085/tcp,<br>:::8085->8085/tcp | Tesla Systems |
| db | PostgreSQL DB for Project Manager | None | 5432/tcp | Tesla Systems |
| vis2code  | NN Model Visualization | 8091 |0.0.0.0:8091->8091/tcp, <br>:::8091->8091/tcp | HongIk University |
| labelling | Dataset Labelling | 8086 |0.0.0.0:8086->80/tcp,<br>:::8086->80/tcp | Weda Co. |
| mariadb | Maria DB for Dataset Labelling | 3306 | 0.0.0.0:3306->3306/tcp,<br> :::3306->3306/tcp | Weda Co. |
| autonn | Automtic Nueral Net Generation |  8087 |0.0.0.0:8087->8087/tcp,<br> :::8087->8087/tcp | ETRI |
| target_image_build | Image (for target deployment) Builder  | 8088 | 0.0.0.0:8088->8088/tcp,<br> :::8088->8088/tcp  | ETRI |
| target_deploy | Deploy image into target | 8089 | 0.0.0.0:8089->8089/tcp,<br> :::8089->8089/tcp | ETRI |