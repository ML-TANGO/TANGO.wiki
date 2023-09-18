## How to build TANGO Docker Image and Run Containers <a name="img_build_container_run"></a>

If you have not installed the docker and docker-compose, please refer to following section.

### Docker and Docker-compose Installation <a name="docker_install"></a>

The descriptions in this sections are based on follow test environments:
* Linux Ubuntu 18.04, 20.04, 22.04 LTS

<details>
    <summary>System Prerequisites</summary>

```bash
sudo apt-get update

sudo apt-get install ca-certificates curl gnupg lsb-release

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
</details>

<details>
    <summary>How to install docker engine</summary>

Refer to following reference for up-to-date information
* [Install Docker Engine](https://docs.docker.com/engine/install/)
* [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

```bash
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

Check the installed `docker` version.

```bash
docker --version
```
</details>

<details>
    <summary>How to install NVIDIA container toolkit</summary>

Refer to following reference for up-to-date information
* [NVIDIA container toolkit installation](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#installation-guide)

TANGO can use GPU resources in some containers such as bms, autonn_nk, autonn_bb, etc.
You would consider installing NVIDIA container toolkit.
* Make sure you have installed the NVIDIA driver and Docker 20.10 for your linux machine.
  * refer to 
     * [NVIDIA Driver Installation Quickstart Guide - Package Manager - Ubuntu LTS ](https://docs.nvidia.com/datacenter/tesla/tesla-installation-notes/index.html#ubuntu-lts)
     * [How to find NVIDIA driver version on Linux](https://www.cyberciti.biz/faq/check-print-find-nvidia-driver-version-on-linux-command/)
  * You do not need to install the CUDA toolkit on the host, but **the driver need to be installed**.
  * With the release of Docker 19.03, usage of nvidia-docker2 packages is deprecated since NVIDIA GPUs are now natively supported as devices in the Docker runtime.

```bash
$ distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
$ curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
$ curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
$ sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit
$ sudo systemctl restart docker
```

</details>

<details>
    <summary>How to install docker-compose</summary>

Refer to following reference for up-to-date information
* [docker-compose](https://github.com/docker/compose)

Note that `docker compose` and `docker-compose` are different. Ther former is subcommand `compose` of `docker`.
* [Difference between "docker compose" and "docker-compose"](https://stackoverflow.com/questions/66514436/difference-between-docker-compose-and-docker-compose)

```bash
sudo curl -L "https://github.com/docker/compose/releases/download/v2.6.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
* you can check the latest version info at https://github.com/docker/compose/releases/

```bash
sudo chmod +x /usr/local/bin/docker-compose
```

Check the installed `docker-compose` version.
```bash
docker-compose --version
```
</details>


### TANGO repository clone <a name="repo_clone"></a>

Once you have installed docker and docker-compose in your local host system, you can clone the GitHub TANGO repository into local host

If you have registered your public key with your github ID, you can use following command
```bash
git clone git@github.com:ML-TANGO/TANGO.git
```

Please refer to  [How to Add SSH Keys to Your GitHub Account](https://www.inmotionhosting.com/support/server/ssh/how-to-add-ssh-keys-to-your-github-account/).


### TANGO image build and run<a name="tango_run"></a>

After cloning TANGO repository into your local host, change working directory into local TANGO repository.

```bash
cd TANGO
```

Build docker images and run the containers with `docker-compose` command.

```bash
docker-compose up -d --build
```
> Note 
> * run above command at directory where `docker-compose.yml` file is located.
> * `docker-compose up -d --build` requires a lot of times and sometimes it seems do nothing but it does something. **Be patient!!**

If you're in low bandwidth Internet environment or using problematic DNS server, from time to time `docker-compose up -d --build` command would be interrupted by following errors(`Temporary failure in name resolution`):
```
failed to solve: rpc error: code = Unknown desc = failed to solve with frontend dockerfile.v0: 
failed to create LLB definition: 
failed to do request: Head "https://registry-1.docker.io/al tcp: lookup registry-1.docker.io: 
Temporary failure in name resolution
```
If this is your case, you should repeatedly run  `docker-compose up -d --build`  before to get the following message(**FINISHED**):
```
[+] Building 1430.5s (114/114) FINISHED
...
...
Use 'docker scan' to run Snyk tests against images to find vulnerabilities and learn how to fix them
[+] Running 9/10
...
```

Once previous step completes successfully, following docker container images and containers can be found in your local host system.

**Example list of Docker images**

```bash
$ docker image ls | grep tango
tango-code_gen          latest    34cf7e11edcb   4 minutes ago    16.2GB
tango-viz2code          latest    7f6a3f83c99d   10 minutes ago   8.92GB
tango-bms               latest    72fb1b5e3fa0   12 minutes ago   7.27GB
tango-autonn_yoloe      latest    0264b9335389   13 minutes ago   16.6GB
tango-project_manager   latest    03a04bfb2bcb   20 minutes ago   1.95GB
tango-kube_deploy       latest    e19d929c98de   20 minutes ago   1.6GB
tango-cloud_deploy      latest    1ea4c02c1f25   21 minutes ago   1.34GB
tango-ondevice_deploy   latest    9ecadad31d0f   21 minutes ago   978MB
tango-labelling         latest    32fa6ce9af2a   4 days ago       11.1GB

```
* Note that the name of the docker images generated based on `docker-compose.yml` is prefixed by its folder name (e.g, `'tango-'`)

**Example list of Docker containers**
```bash
$ docker ps -a --format "table {{.Image}}\t{{.Names}}\t{{.Status}}\t{{.Command}}\t{{.Ports}}"
IMAGE                   NAMES                     STATUS                                  COMMAND                  PORTS
tango-project_manager   tango-project_manager-1   Up 2 seconds                            "sh -c 'chmod 777 ./…"   0.0.0.0:8085->8085/tcp, :::8085->8085/tcp
tango-autonn_yoloe      tango-autonn_yoloe-1      Up 2 seconds                            "/opt/nvidia/nvidia_…"   0.0.0.0:8090->8090/tcp, :::8090->8090/tcp
tango-labelling         tango-labelling-1         Up 3 seconds                            "./start.sh"             0.0.0.0:8086->80/tcp, :::8086->80/tcp, 0.0.0.0:8095->10236/tcp, :::8095->10236/tcp
tango-code_gen          tango-code_gen-1          Up 1 second                             "sh -c 'cd /app && p…"   0.0.0.0:8888->8888/tcp, :::8888->8888/tcp
tango-viz2code          tango-viz2code-1          Exited (1) 2 seconds ago                "sh -c 'cd ./visuali…"
tango-bms               tango-bms-1               Up 3 seconds                            "sh -c 'python manag…"   0.0.0.0:8081->8081/tcp, :::8081->8081/tcp
postgres:latest         tango-postgresql-1        Restarting (1) Less than a second ago   "docker-entrypoint.s…"
tango-ondevice_deploy   tango-ondevice_deploy-1   Up 3 seconds                            "sh -c 'cd /app && p…"   0.0.0.0:8891->8891/tcp, :::8891->8891/tcp
tango-kube_deploy       tango_k8s                 Exited (1) 2 seconds ago                "bash -c 'cd /app &&…"
registry                registry                  Up 2 seconds                            "/entrypoint.sh /etc…"   0.0.0.0:8903->5000/tcp, :::8903->5000/tcp
tango-cloud_deploy      tango-cloud_deploy-1      Up 3 seconds                            "/init"                  0.0.0.0:7007->7007/tcp, :::7007->7007/tcp, 0.0.0.0:8080->8080/tcp, :::8080->8080/tcp, 0.0.0.0:8890->8890/tcp, :::8890->8890/tcp
```
* Note that the name of the docker containers genrated based on `docker-compose.yml` is prefixed by its folder name (e.g, `'tango-'`) and suffixed by the its instance ID (e.g, `'-1'`).

**TANGO in Web-browser**

Now you can launch web browser and open URL `http://localhost:8085` or `http://aaa.bbb.ccc.ddd:8085`.

* `aaa.bbb.ccc.ddd` is your host's DNS address or IP address.
* `8085` is published port from `TANGO_web_1` container, which acts as front-end server of TANGO.

Then you can see the login page of TANGO as follows:

<img src="https://raw.githubusercontent.com/ML-TANGO/TANGO/main/docs/media/TANGO_init_screen.png" alt="TANGO Screenshot" width="600px"/>


Once you can find the login page in the web browser, register new account and password and use the newly created account and password to login.


----

## How to cleanup docker images and container instances <a name="clean_up"></a>

When you want remove all the images and containers previously built and run, you can use following commands;
```bash
# tear down all containers and remove all docker images created and volumes.
$ docker-compose down --rmi all --volumes

#or tear down all containers and remove all docker images created except for volumes.
$ docker-compose down --rmi all 

# remove all images in the local docker host for preventing cached image layers side effect
# when you are to build from the zero base.
docker system prune -a

# remove labelling dataset related folder if you want to start from the empty datasets
$ sudo rm -rf ./labelling/data/
$ sudo rm -rf ./labelling/datadb/
$ sudo rm -rf ./labelling/dataset/
```

> **Note**  
> * Run above command at project root directory (e.g `'TANGO'`) where `docker-compose.yml` file is.
> * After running of above commands, your account on project manager as well as datasets prepared with `labelling` tool are removed, due to  `--volumes` option.
> * Hence, you recreate account for project manager and dataset from the scratch.

----

## How to run containers (for unit test) <a name="per_container_run"></a>

Currently we have following component containers;

* **labelling** : dataset labelling authoring tool: 
* **autonn**: automatic neural network creation: 
* **target_image_build**: target deployment image build
* **target_deploy**: image deployment to target: 

For testing or debugging of the individual component container, you want to run container individually.

First of all, check your current working branch is `main`.

```bash
$ git branch -a
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
  remotes/origin/sub
```


<details>
    <summary>labelling: container for labelling tool </summary>

Change current working directory into `labelling` and image build with `Dockerfile`
```bash
cd labelling
docker build -t labelling .
```

`labelling` container run
```bash
docker run -d --name labelling -p 8086:80 labelling:latest
```
</details>


<details>
    <summary> autonn: container for automatic neural network creationn </summary>

:warning:<span style='background-color:#dcffe4'>Currently, autonn consists of two different NAS modules, **neck-nas** and **backbone-nas**.</span>  
You should build both of them at each directory respectively.
***
For **backbone NAS**, change current working directory into `autonn/backbone-nas` and  image build with `Dockerfile`

```bash
cd ../autonn/backbone_nas
docker build -t autonn_bb .
```

`autonn_bb` container run  
Be careful not to get the port number wrong, `8087` is allocated for backbone-nas

```bash
docker run -d --name autonn_bb -p 8087:8087 -v autonn_bb:latest
```

If CUDA is available, you can use `--gpus=all` options

```bash
docker run -d --gpus=all --name autonn_bb -p 8087:8087 autonn_bb:latest
```

When you run into shared memory shortage, you should use `--ipc=host` options

```bash
docker run -d --gpus=all --ipc=host --name autonn_bb -p 8087:8087 autonn_bb:latest
```

***
Similary for **neck NAS**, change current working directory into `autonn/neck-nas` and  image build with `Dockerfile`

```bash
cd ../autonn/neck_nas
docker build -t autonn_nk .
```

`autonn_nk` container run  
Be careful not to get the port number wrong, `8089` is allocated for neck-nas

```bash
docker run -d --name autonn_nk -p 8089:8089 autonn_nk:latest
```

If CUDA is available, you can use `--gpus=all` options

```bash
docker run -d --gpus=all --name autonn_nk -p 8089:8089 autonn_nk:latest
```

When you run into shared memory shortage, you should use `--ipc=host` options

```bash
docker run -d --gpus=all --ipc=host --name autonn_nk -p 8089:8089 autonn_nk:latest
```
</details>


<details>
    <summary>target_image_build: container for target deployment image build</summary>

Change current working directory into `target_image_build` and image build with `Dockerfile`

```bash
cd ../target_image_build/
docker build -t target_image_build .
```

`target_image_build` container run

```bash
docker run -d --name target_image_build -p 8088:8088 target_image_build:latest
```
</details>


<details>
    <summary> target_deploy: container for image deployment to target</summary>

Change current working directory into `target_deploy` and image build with `Dockerfile`

```bash
cd ../target_deploy/
docker build -t target_deploy .
```

`target_deploy` container run
```bash
docker run -d --name target_deploy -p 8089:8089 target_deploy:latest
```
</details>

----