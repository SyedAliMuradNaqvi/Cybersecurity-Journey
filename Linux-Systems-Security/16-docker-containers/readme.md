# Lab 16: Docker Containers

## 📝 Lab Overview
This laboratory documents what containers are and how Docker is installed and used to run one. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise covers container concepts, how containers compare with virtual machines, installing Docker from its own software repository, managing the Docker service, and running and listing a first container.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`
*   **Internet Access:** the NAT adapter, used to download the Docker repository and the `hello-world` image

---

## 🔍 Deep-Dive: Understanding Containers & Docker

### 1. What Containers Are
Containers are packages that bundle an application with everything it needs to run: its code, runtime, and libraries.
*   **Key points:** containers are lightweight, portable, and fast.
*   **Origin:** the concept came from the shipping container, which moves unchanged between a truck and a ship.
*   **OS-level virtualization:** containers virtualize at the operating system level, and multiple containers run on a single operating system.
*   **Benefits:** containers are very lightweight, boot up in a matter of seconds, and take a fraction of the disk and memory space.
*   **DevOps:** containers and Docker are significant in DevOps.

### 2. Containers vs. Virtual Machines
*   Containers do not replace virtual machines.
*   A virtual machine virtualizes the hardware, while a container virtualizes the operating system.
*   Containers can run within virtual machines.

| Layer, Bottom to Top | Virtual Machines | Containers |
| :--- | :--- | :--- |
| **1** | Physical server | Physical or VM server |
| **2** | Hypervisor, such as VMware ESX/ESXi | Host operating system |
| **3** | Virtual machines, each with its own OS and app | Container runtime, Docker |
| **4** | none | Containers, each with an app |

| Value | Stronger Option |
| :--- | :--- |
| **Boot speed** | Containers |
| **Footprint size** | Containers |
| **Maturity** | Virtual machines |
| **Security** | Virtual machines |
| **Ease of patching** | Containers |
| **Developer agility** | Containers |

### 3. What Docker Is
Docker is a container management technology, developed by Solomon Hykes and released in March 2013. It handles the entire lifecycle of containers:
*   Creating them from images
*   Running them consistently
*   Stopping or removing them when needed
*   Managing networks, storage, and resources between containers

### 4. How Docker Works
*   **Docker client:** the `docker` command that you type.
*   **Docker daemon:** the `dockerd` service that does the work for the client.
*   **Image:** the package a container is created from.
*   **Docker Hub:** the online library where images are pulled from when they are not found locally.

---

## 🛠️ Verification & Command Execution Ledger

The following commands were deployed to install Docker and run a container:

### 🔎 Checking for Docker
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`rpm -qa \| grep [name]`** | Lists the installed packages whose names contain the text. `-q` queries and `-a` covers all packages. | `rpm -qa \| grep docker` |

### 📦 Installing Docker
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`dnf -y install dnf-plugins-core`** | Installs the `dnf` plugins, which include the `config-manager` command. | `dnf -y install dnf-plugins-core` |
| **`dnf config-manager --add-repo [URL]`** | Adds a software repository, which Docker needs because it is not in the default Rocky Linux repositories. | `dnf config-manager --add-repo https://download.docker.com/linux/rocky/docker-ce.repo` |
| **`dnf install [packages]`** | Installs Docker with its client, runtime, and plugins. | `dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin` |

### 🐳 Docker Service
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`systemctl start docker`** | Starts the Docker service. | `systemctl start docker` |
| **`systemctl enable docker`** | Makes the Docker service start at boot. | `systemctl enable docker` |
| **`systemctl status docker`** | Shows whether the Docker service is running. | `systemctl status docker` |

### 📦 Containers
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`docker --version`** | Shows the installed Docker version. | `docker --version` |
| **`docker run [image]`** | Creates and starts a container from an image, pulling the image first when it is not found locally. | `docker run hello-world` |
| **`docker ps -a`** | Lists all containers, including the ones that have stopped. Without `-a` only running containers are listed. | `docker ps -a` |

---

## 🔧 Hands-on Case Study: Installing & Starting Docker

This objective documents checking for Docker, installing it from the Docker repository, and starting its service. The installation commands come from Docker's own page for Rocky Linux, `https://docs.docker.com/engine/install/rockylinux/`.

```bash
rpm -qa | grep docker
dnf -y install dnf-plugins-core
dnf config-manager --add-repo https://download.docker.com/linux/rocky/docker-ce.repo
dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
rpm -qa | grep docker
systemctl start docker
systemctl enable docker
systemctl status docker
```
| Package | Purpose |
| :--- | :--- |
| **`docker-ce`** | The Docker engine, which includes the `dockerd` daemon |
| **`docker-ce-cli`** | The `docker` command-line client |
| **`containerd.io`** | The container runtime that Docker uses |
| **`docker-buildx-plugin`** | Extended support for building images |
| **`docker-compose-plugin`** | Support for running multi-container applications |

*   **Before installing:** the first `rpm -qa | grep docker` finds nothing, so Docker is not installed.
*   **After installing:** the same command lists `docker-ce`, `docker-ce-cli`, `docker-ce-rootless-extras`, `docker-buildx-plugin`, and `docker-compose-plugin`.
*   **Service:** `systemctl enable docker` creates a link so the service starts at boot. `systemctl status docker` then shows `enabled` and `active (running)`, with `dockerd` as the main process and `docker.socket` as the trigger.
*   **Note:** Docker's page shows these commands with `sudo`, which is not needed in a root shell.

![Rocky Linux Docker Service](rocky-linux-docker-service.png)
*Figure 1: Terminal console listing the installed Docker packages with `rpm -qa`, then starting, enabling, and checking the Docker service with `systemctl`.*

---

## 📂 Hands-on Case Study 2: Running a Container

This objective documents running a first container and listing it.

```bash
docker --version
docker run hello-world
docker ps -a
```
*   **Version:** `docker --version` reports `Docker version 29.10.1, build c48360f`.
*   **Run:** `docker run hello-world` does not find the image locally, so it pulls `hello-world` from the Docker library. The container then prints `Hello from Docker!`, which shows that the installation works.
*   **What happened:** the message lists four steps. The Docker client contacted the daemon, the daemon pulled the image from Docker Hub, the daemon created a container from that image to run its program, and the daemon streamed the output back to the client, which sent it to the terminal.
*   **Listing:** `docker ps -a` shows the container `9632d1f34341`, created from the `hello-world` image to run `/hello`, with the status `Exited (0)`. It finished successfully after printing its message, and Docker gave it the name `great_pike`.

![Rocky Linux Docker hello-world Container](rocky-linux-docker-hello-world.png)
*Figure 2: Terminal console showing the Docker version, the `hello-world` container being pulled and run, and `docker ps -a` listing the container as exited.*
