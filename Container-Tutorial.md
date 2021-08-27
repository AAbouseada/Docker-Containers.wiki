## In this tutorial I will show you how to setup a docker container environment with a persistent volume
1. Download Docker for [Windows](https://hub.docker.com/editions/community/docker-ce-desktop-windows/)  / [Mac](https://hub.docker.com/editions/community/docker-ce-desktop-mac)  / [Linux](https://docs.docker.com/engine/install/centos/)


2. Download VSCode For [Windows, Mac, Linux](https://code.visualstudio.com/Download)


3. Install Remote Development Extension Pack

       ![](https://github.com/AAbouseada/Docker-Containers/blob/89ad45e5077189940a3860939a12852d76ff2aa3/Tutorial%20Gifs/remote%20development%20.gif)

4. To download the gradle image, open a Terminal/Powershell and type:

       `docker pull gradle`
       
    ![](https://github.com/AAbouseada/Docker-Containers/blob/89ad45e5077189940a3860939a12852d76ff2aa3/Tutorial%20Gifs/docker%20pull%20gradle.gif)


5. After the image is done downloading, now its time to create the container with a persistent volume:

   You will need to change desired_path to the path you want to mount, in this example I will use /home/ed/Documents/cse3341/

       `docker create -it --entrypoint /bin/bash --name cse3341 -v desired_path:/home/gradle/ gradle -s`
   ![](https://github.com/AAbouseada/Docker-Containers/blob/89ad45e5077189940a3860939a12852d76ff2aa3/Tutorial%20Gifs/creating%20a%20container%20with%20presistent%20volume.gif)


6. Start the container you just created:

       `docker start cse3341`
    ![](https://github.com/AAbouseada/Docker-Containers/blob/89ad45e5077189940a3860939a12852d76ff2aa3/Tutorial%20Gifs/starting%20a%20container.gif)

7. To attach to a running In Visual Studio Code, click on the green extension on the bottom left and then select attach to a running container.
    ![](https://github.com/AAbouseada/Docker-Containers/blob/89ad45e5077189940a3860939a12852d76ff2aa3/Tutorial%20Gifs/attaching%20to%20a%20running%20container2.gif)

8. To add a new working directory, go to File -> Add Folder to Workspace... and then select your path. In this example the path is /home/gradle/
    ![](https://github.com/AAbouseada/Docker-Containers/blob/89ad45e5077189940a3860939a12852d76ff2aa3/Tutorial%20Gifs/workspace2.gif)

Testing out the persistent volume:
![](https://github.com/AAbouseada/Docker-Containers/blob/89ad45e5077189940a3860939a12852d76ff2aa3/Tutorial%20Gifs/persistent%20volume.gif)

Testing out python and java:
![](https://github.com/AAbouseada/Docker-Containers/blob/89ad45e5077189940a3860939a12852d76ff2aa3/Tutorial%20Gifs/python2.gif)
![](https://github.com/AAbouseada/Docker-Containers/blob/89ad45e5077189940a3860939a12852d76ff2aa3/Tutorial%20Gifs/java2.gif)


# Some useful commands to know for docker:

To see a list of all containers: `docker ps -a`

To see a list of running containers: `docker ps`

To stop a running container: `docker kill container_name or container_id`

To start a stopped container: `docker start container_name or container_id`

To attach your current terminal to a container: `docker attach container_name or container_id`