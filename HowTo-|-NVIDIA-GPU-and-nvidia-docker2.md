# How to install GPU Driver and CUDA driver

References:
* [NVIDIA CUDA Installation Guide for Linux](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#abstract)
* [Install NVIDIA Graphic Driver](https://www.server-world.info/en/note?os=Ubuntu_20.04&p=nvidia&f=1)

If your Computer has NVIDIA Graphic cards, Install NVIDIA Graphic Driver to improve Graphics related performance.

## Step 01: Disable [nouveau] driver that is loaded by default as generic graphic driver.

Run following command as root or sudo
```bash
```

## Step 02 : Check Driver Version for your Graphic Card on NVIDIA official site




----

# How to install nvidia-docker2


## Installation of nvidia-dcoker2
```bash
#-----------------------------------
# repo and GPG key configuration
#-----------------------------------
$ distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \      
  && curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \      
  && curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \            
  sed 's#deb [https://#deb](https://github.com/#deb) [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] [https://#g'](https://github.com/#g') | \            
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

#-----------------------------------
# nvidia-docker install with apt-get
#-----------------------------------
$ sudo apt-get update
$ sudo apt-get install -y nvidia-docker2

#-----------------------------------
# restart docker service
#-----------------------------------
$ sudo systemctl restart docker
```

## How to check installation of nvidia-docker

```bash
$ docker run --rm --gpus all ubuntu:18.04 nvidia-smi
```
**example output**  
```
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 460.73.01    Driver Version: 460.73.01    CUDA Version: 11.2     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  GeForce RTX 3090    Off  | 00000000:01:00.0  On |                  N/A |
| 48%   44C    P8    36W / 370W |    671MiB / 24267MiB |      4%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
                                                                               
+-----------------------------------------------------------------------------+
| Processes:                                                                  |
|  GPU   GI   CI        PID   Type   Process name                  GPU Memory |
|        ID   ID                                                   Usage      |
|=============================================================================|
+-----------------------------------------------------------------------------+
```

## How to use GPU resources in your docker container

References:
* [Nvidia-docker install](https://dongle94.github.io/docker/docker-nvidia-docker-install/)
* [install-dcoker.sh](https://gist.github.com/nathzi1505/d2aab27ff93a3a9d82dada1336c45041)

You can specify GPU resource when execute `git run` commands as follows:

**using --gpus option**  

```bash
$ docker run --rm --gpus all ubuntu:18.04 nvidia-smi
```
If you want to use specific GPU, you can use the GPU device number `0`, `1`, `2`, etc. instead of `all`.
```bash
$ docker run --rm --gpus 0 ubuntu:18.04 nvidia-smi
```

**using --runtime and environment variable**  

You should specify `NVIDIA_VISIBLE_DEVICES` environment varialbe with `--runtime` option
```bash
$ docker run --rm --runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all ubuntu:18.04 nvidia-smi
```
Also you can specify the GPU device number instead of `all` as follows:
```bash
$ docker run --rm --runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=0 ubuntu:18.04 nvidia-smi
```


## Enabling GPU access with Compose

References
* [Enabling GPU access to service containers](https://docs.docker.com/compose/gpu-support/#enabling-gpu-access-to-service-containers)














