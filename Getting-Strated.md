This guide will help you get started with Kloudlite. 
It will show you how to attach your cluster, create an environment, 
set up your workspace to access and intercept services of the environment.

> **Note:** The quickest way to start using Kloudlite is to use our hosted solution. Login and set up your free account.

## Quick start

### Attach Your Cluster

Attach your cluster in infrastructure section of Kloudlite dashboard by providing the cluster name and visibility.

![area2](https://github.com/user-attachments/assets/0364a0ef-a4f0-4352-961d-3071f531b69e)


Follow the instructions to attach the cluster


![highq](https://github.com/user-attachments/assets/4e3a8d91-d5d1-4ee3-8e60-413459c2c742)




Above instructions will help you install the Kloudlite agent on your cluster and connect it to Kloudlite. Once connected 
it will come online.

> **Important Note:** You need to have capability to run pods with [NetAdmin capililities](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) for kloudlite to 
run wireguard and intercept services.


### Create and Setup an Environment
Create a new environment in Kloudlite by providing an environment name and the cluster 
reference.

![create-env](https://github.com/user-attachments/assets/046b9ff6-f187-4f57-8009-5d59866fddc6)


#### Once environment is created you can 
- Create applications
![create-app](https://github.com/user-attachments/assets/26e4bba4-2882-435c-a815-73c9f0771aa3)

- Add configs and secrets

### Install Kloudlite CLI
Kloudlite CLI is a command line tool that allows you to interact with Kloudlite. 
It provides a set of commands to manage workspaces and access environments.

> **Prerequisites:** kl will run docker containers. Make sure you have docker installed.

##### Install using curl
```bash
curl 'https://kl.kloudlite.io/kloudlite/kl!?select=kl' | bash
```

##### Login to Kloudlite
```bash
kl auth login
```

![kl login](https://github.com/user-attachments/assets/4ed36bed-81a1-470b-838b-49f9438a8662)


For detailed guide you can refer to [kl repository](https://github.com/kloudlite/kl)

### Set Up Your Workspace

Once `kl` is installed and authenticated, you can set up your workspace to connect to the environment.

##### Choose your workspace directory and create a `kl.yaml` file with the following command:
```bash
mkdir kl-workspace
cd kl-workspace
kl init
```
![kl init](https://github.com/user-attachments/assets/b0c48a28-d2a3-4443-8d2a-5d14274ff37f)

You will be prompted to select kloudlite account and the default environment this workspace will connect to. Once selected, a `kl.yml` file with the environment details will be created.

> **Note:** Ensure that you have configs and secrets added to the environment before adding them to the local workspace.

##### You can now add necessary configs, secrets, from the environment to the local workspace with the following commands:

```bash
# Add config to your local workspace
kl add config
```

```bash
# Add secret
kl add secret
```

```bash
# Add configmount
kl add config-mount <file-path>
```

##### Add necessary packages to the local container using `pkg` command

```bash
kl pkg add nvim
```

> **Note:** You can search for available packages using `kl pkg search <package-name>` or from [nixhub.io](https://www.nixhub.io/)

### Access & Intercept Environment

As we have configured our workspace you can start and connect to your workspace

##### You can start and access workspace (development container) using the following command:
```bash
kl box ssh
```

This command creates a development container and mounts your codebase to it. The container will include all necessary configs, secrets, resources, and packages. You can now start developing your application.

The container runs an SSH service. You can also attach your IDEs like VSCode or IntelliJ to the container and start developing your application.

> **Note:** The running container is already connected to the environment using wireguard. And also service disvovery is configured
to resolve the domains of the services in the environment.

As you are in same network now you can access the apps running in the environment using their name.

##### Intercept the traffic of the apps running in the environment using the following command:
```bash
kl intercept start -p <remote-port>:<local-port>
```
You will be prompted to select the app you want to intercept.

Now all the traffic to the remote application running in the environment will be 
intercepted and redirected to the local port. 

##### Use the following command to stop the interception:
```bash
kl intercept stop
```

**For more detailed explanation check reference guide [here](/reference-guide)**