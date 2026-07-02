# **Softing License Server**

## Introduction

The License Server is a Softing software package used for activating software licenses for other Softing products.

**Table of Contents**

  1. [**License Server for native Windows**](#license-server-for-native-windows)
  2. [**License Server Enduser Tools**](#license-server-enduser-tools)
  3. [**License Server in Containerized Linux**](#license-server-in-containerized-linux)
  4. [**License Server in Containerized Linux with Windows Host**](#bind-mounts-for-windows)


## License Server for native Windows

Installing licenseServer on Windows:


1. Download the Softing License Manager exe installation file from the [product page](https://industrial.softing.com/products/licenseserver.html).

2.  Double-click the downloaded file to start the software installation.

3.  Select your installation language.

4.  Click [OK] and follow the on-screen instructions.

5.  Select the option Softing Floating License Server from the feature list

6.  Click [Next] and [Install].

7.  Follow the on-screen instructions.

8.  If the Files in Use dialog is shown, select the default setting Automatically close and attempt to restart application and click [OK].

9.  When the Softing Industrial Automation GmbH licenseServer is installed, click [Finish] to exit the installation wizard.

![Install wizard](./Install_Wiz_Select_FL_Server.png)

**NOTE**: Before opening and using the Softing Industrial Automation GmbH licenseServer application, you must restart your PC to complete the installation. Before restarting, ensure that all currently open projects and files are saved to avoid losing your work.
 

10. Click [Yes] to restart your computer and activated the application or click [No] to wait till next time you start your PC.


## License Server in Containerized Linux

The Docker container on Docker Hub can be found at [this link](https://hub.docker.com/r/softingindustrial/floating-license-server).

To start the container, run the following command. The image will be pulled and the container started.

```bash
docker container run\
    --name licsrv\
    -p 6200:6200\
    --volume $(pwd)/license_files:/licsrv/licenses\
    softingindustrial/floating-license-server
```

**NOTE**: Replace `licsrv` with the name of the container used in a real-world scenario.

### Retrieve the license server Host information

To activate licenses, the Host Id provided by the license server must be used. The Host Id is specific to the host on which the server is run.

Steps to get the Host Id from the containerized licensing server:

1. From container logs:

    ```bash
    docker container logs licsrv
    ```
    Output:

    ```
    ...
    [2021-05-26 13:38:30] HostId: a476a2de-ca10-11e9-80d8e98fa9baf9c85
    ...
    ```

    The line above shows the Host Id information.

1. From log file: the command `docker exec -it licsrv cat /licsrv/lmx-serv.log` will show the same output.

### Steps to activate a license using Softing's web interface

1. Log in to [Softing web portal](https://industrial.softing.com/login)

1. Navigate to **Licenses->Register License** 

1. Fill in the purchased license activation key in the `License key` field

1. Fill in the Host Id information retrieved as indicated in the previous sub-chapter

1. Click `Register License`

1. Download and store the generate `*.lic` file

### Activating newly copied licenses

The downloaded `*.lic` files need to be copied to the mounted volume of the Docker container. This is how the license server will use them, stored in the persistent volume.

Once the new license files are copied to the shared volume, the container needs to be restarted in order for the new files to be activated.

```
docker restart licsrv
```
### Technical Data

| Name            | Value                     |
| :-------------  | :-----------------------  |
| Environment     | Ubuntu 18.04 LTS          |
| Port            | 6200                      |
| Licenses Volume | /licsrv/licenses          |
| Config File     | /licsrv/lmx-serv.cfg      |
| Log File        | /licsrv/lmx-serv.log      |
| Address         | IP-Address from Host      |

### Logs

To view the logs of the Docker container run the following commands:

1. If the container is run with the `-it` (interactive) option, it will display all standard output and error messages in the terminal. If it is run with the `-d` option (daemon), the output logs can be retrieved via a docker command:

    ```bash
    docker container logs licsrv
    ```

    The output should look similar to the following, in both cases (interactive and daemon):
    ```
    [2021-05-26 13:38:30] LM-X License Server v4.9.23 build 74220bf8 on softing_licsrv (Linux_x64)
    [2021-05-26 13:38:30] Copyright (C) 2002-2020 X-Formation. All rights reserved.
    [2021-05-26 13:38:30] Website: https://www.lm-x.com https://www.x-formation.com
    [2021-05-26 13:38:30] License server has pid 1.
    [2021-05-26 13:38:30] Serving licenses for vendor SOFTING.
    [2021-05-26 13:38:30] WARNING: It is not recommended to run license server as root.
    [2021-05-26 13:38:30]
    [2021-05-26 13:38:30] License server using TCP IPv4 port 6200.
    [2021-05-26 13:38:30] License server using TCP IPv6 port 6200.
    [2021-05-26 13:38:30] License server using UDP IPv4 port 6200.
    [2021-05-26 13:38:30] Reading licenses...
    [2021-05-26 13:38:30] License file(s):
    [2021-05-26 13:38:30] /licsrv/licenses/<license_file>.lic
    [2021-05-26 13:38:30] Log file path: /licsrv/lmx-serv.log
    [2021-05-26 13:38:30] Log to stdout: Yes
    [2021-05-26 13:38:30] Log format: Normal
    [2021-05-26 13:38:30] Configuration file path: /licsrv/config/lmx-serv.cfg
    [2021-05-26 13:38:30] Serving following features:
    [2021-05-26 13:38:30] SDEX Suite (v1.0) (5 license(s)) shared on: HOST USER VIRTUAL license type: additive
    [2021-05-26 13:38:30]
    [2021-05-26 13:38:30] HostId: a476a2de-ca10-11e9-80d8e98fa9baf9c85
    [2021-05-26 13:38:30] To administrate the license server go to your enduser directory and run the License Server Client.
    [2021-05-26 13:38:30] Ready to serve...
    ```

1. In the output above the path to the licensing server log file. The command `docker exec -it licsrv cat /licsrv/lmx-serv.log` will show the same output, extracting the content of the log file from the container.

### Volumes

**License files**

The Docker image from which the container is created is configured with a default internal Docker volume of `/licsrv/licenses`, into which the license files can be copied for the server to activate. 

This internal volume can be mapped to the host machine in two ways:

- **Docker [Volumes](https://docs.docker.com/storage/volumes/)**:

    ```bash
    docker container run\
        --name licsrv\
        -p 6200:6200\
        --volume licenses:/licsrv/licenses\
        softingindustrial/floating-license-server
    ```

    In the second line from the bottom a Docker volume is mapped to the internal container volume. If the volume does not exist, it will be created.

    A Docker volume can be created by `docker volume create --name licenses` beforehand, if needed.

    To copy files to the volume execute the following (files will be stored in an internal Docker directory on the host):

    ```
    docker cp ./*.lic licsrv:/licsrv/licenses
    ```

- **Docker [Bind Mounts](https://docs.docker.com/storage/bind-mounts/)**:

    ```
    docker container run\
        --name licsrv\
        -p 6200:6200\
        --volume $(pwd)/softing/licenses:/licsrv/licenses\
        softingindustrial/floating-license-server
    ```

    To copy files to the volume the license files need to be copied normally to the specified directory (i.e.: `$(pwd)/softing/licenses` in the example).

    In the second line from the bottom a Docker bind mount is mapped to the internal container volume. The full path must be given to the directory on the host, which will be mounted as a bind mount.

**Server configuration file**

Similarly to the license files volumes, the container provides a way to expose the configuration file as well.

The default volume path for this is `/licsrv/config` and the file name is `lmx-serv.cfg`.

A number of parameters can be configured, based on the official X-Formation [documentation](https://docs.x-formation.com/display/LMX/License+server+configuration+file).

The container must be restarted in order for the changes to take effect.

Mounting the volume should be done by using Docker Volumes:
 - create volume: `docker volume create config_volume`
 - start the container with the created volume:
     ```bash
     docker container run\
        --name licsrv\
        -p 6200:6200\
        --volume licenses:/licsrv/licenses\
        --volume config_volume:/licsrv/config\
        softingindustrial/floating-license-server
     ```

**NOTE**: Use only volumes for the configuration file, not bind mounts. The latter will overwrite the internal container volume, making the configuration file inaccessible.

To edit the configuration file after the volume has been mapped, it can be found in the following path: `/var/lib/docker/volumes/config_volume/_data/lmx-serv.cfg`, where `config_volume` is the name of the Docker volume created.
This path may change depending on host environment.


## Bind Mounts for Windows

**Bind mount license file diretory on Windows host**

The above described scenarios are described for docker environments on linux hosts. If you are running a windows host, the steps are slightly different.
Follow the description above to run the container (as linux container on windows host system).

Then use the following command to retrieve the HostID:

```bash  
docker container logs licsrv
```

![](LM_HostID.png)

Then log in at [mySofting](https://industrial.softing.com/my-softing.html?) and go to *register license*.

![](LM_license_registration.png) 

Enter the *HostID* and the *License Key* you received from Softing and download the *.lic*-File to your host.

Go to the host and create a new folder you want to use as license store. In this example, the folder *docker_volume* was created in the following path: *C:\Users\fch\docker_volume*

After the folder was created, it can be shared/bind mounted to the docker environment:

![](LM_BindMount.png)

Now the downloaded *.lic*-File can be copied to the created folder.

With the following command, the license server is started together with the created folder/volume and the included license file:

```bash  
docker container run -d -p 6200:6200 --name licsrv --volume c:\users\fch\docker_volume:/licsrv/licenses softingindustrial/floating-license-server
```

The last step is to activate the license server in the SDEX Suite product:

![](LM_activate_licsrv.png) 

Use the IP-Address from the host system and the port 6200. Click on save, navigate to operation and toggle a restart of the application to apply the changes.
If the license was generated/detected correctly it will be shown on the license overview page:

![](LM_license.png) 

**Hint:** The licsrv needs a restart, everytime new licenses are copied to the bind mounted volume to apply the new licenses!
