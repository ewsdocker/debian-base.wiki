# ewsdocker/debian-base

**ewsdocker/debian-base** is a version of the [nimmis/docker-ubuntu](https://github.com/nimmis/docker-ubuntu) docker image modified for use with **Debian 9**.  It adds several system utilities and libraries that are nominally required to properly utilize the **library/debian** docker image, and adds system initialization and supervisor functions for better control.  

<<<<<<< HEAD
A pre-made docker image of **ewsdocker/debian-base** is available from [ewsdocker](https://hub.docker.com/r/ewsdocker/debian-base/).

______
### Packages
Among the additional packages are  
<ul>
  <li><b>apt</b></li>
  <li><b>apt-transport-https</b></li>  
  <li><b>cron</b></li> 
  <li><b>curl</b></li>
  <li><b>git</b></li>
  <li><b>less</b></li>
  <li><b>libcurl3-gnutls</b></li>
  <li><b>locales</b></li>
  <li><b>logrotate</b></li> 
  <li><b>nano</b></li> 
  <li><b>patch</b></li> 
  <li><b>psmisc</b></li>
  <li><b>software-properties-common</b></li>
  <li><b>sudo</b></li> 
  <li><b>supervisor</b></li>
  <li><b>syslog-ng</b></li> 
  <li><b>syslog-ng-core</b></li> 
  <li><b>unzip</b></li> 
  <li><b>wget</b></li> 
  <li><b>zip</b></li>
</ul>
______
### Documentation
Documentation for this docker image is provided by the original [nimmis/docker-ubuntu](https://github.com/nimmis/docker-ubuntu) docker image documentation at https://github.com/nimmis/docker-ubuntu.

When following the narrative, replace [nimmis/docker-ubuntu](https://github.com/nimmis/docker-ubuntu) with **ewsdocker/debian-base**, and **ubuntu** with **debian**.  The provided functions and utilities are identical to the original image, except that they are being run under **Debian**.

______
### Creating a container
The following command will create a docker container named *base* and start a console version of *bash*:

    docker run -it \
               --rm \
               --name=base \
           ewsdocker/debian-base  
______
## Simple tests

#### Test 1
Copy the docker command above (**Creating a container**) and paste it into a docker host command line to create a temporary docker container named *base*.  The docker container will display it's startup status, something like this:

    docker run -it --rm --name=base ewsdocker/debian-base:latest  
    *** open logfile  
    *** Run files in /etc/my_runonce/  
    *** Run files in /etc/my_runalways/  
    *** Booting supervisor daemon...  
    *** Supervisor started as PID 6  
    2017-12-27 01:33:15,975 CRIT Set uid to user 0  
    *** Started processes via Supervisor......  
    crond                            RUNNING   pid 10, uptime 0:00:03  
    syslog-ng                        RUNNING   pid 9, uptime 0:00:03  

Press the Ctrl/C combination and the container should exit, something similar to  

    *** Shutting down supervisor daemon (PID 6)...  
    sh: 1: ps: not found  
    *** Killing all processes...  

______
### locale
The following locale is automatically created in the image:

    locale-gen en_US
    update-locale LANG=C.UTF-8 LC_MESSAGES=POSIX  
  
This setting may be changed in the Dockerfile (using the RUN command) when building a new container from the *ewsdocker/debian-base* image, 
=======
A pre-made docker image of **ewsdocker/debian-base** is available from [ewsdocker/debian-base](https://hub.docker.com/r/ewsdocker/debian-base/) at [Docker Hub](https://hub.docker.com).

______
### Packages
Among the additional packages are  
<ul>
  <li><b>apt</b></li>
  <li><b>apt-transport-https</b></li>  
  <li><b>cron</b></li> 
  <li><b>curl</b></li>
  <li><b>git</b></li>
  <li><b>less</b></li>
  <li><b>libcurl3-gnutls</b></li>
  <li><b>locales</b></li>
  <li><b>logrotate</b></li> 
  <li><b>lsb_release</b></li>
  <li><b>nano</b></li> 
  <li><b>patch</b></li> 
  <li><b>psmisc</b></li>
  <li><b>software-properties-common</b></li>
  <li><b>sudo</b></li> 
  <li><b>supervisor</b></li>
  <li><b>syslog-ng</b></li> 
  <li><b>syslog-ng-core</b></li> 
  <li><b>unzip</b></li> 
  <li><b>wget</b></li> 
  <li><b>zip</b></li>
</ul>
______  

### Documentation  

Documentation for this docker image is provided by the original [nimmis/docker-ubuntu](https://github.com/nimmis/docker-ubuntu) docker image documentation at https://github.com/nimmis/docker-ubuntu.  

When following the narrative, replace [nimmis/docker-ubuntu](https://github.com/nimmis/docker-ubuntu) with **ewsdocker/debian-base**, and **ubuntu** with **debian**.  The provided functions and utilities are identical to the original image, except that they are being run under **Debian**.  

______  
### Creating a container  
The following command will create a docker container named *base* and start a console version of *bash*:  

    docker run -it \
               --rm \
               --name=base \
           ewsdocker/debian-base  

______  
## Simple tests  

#### Test 1  
Copy the docker command above (**Creating a container**) and paste it into a docker host command line to create a temporary docker container named *base*.  The docker container will display it's startup status, something like this:  

    docker run -it --rm --name=base ewsdocker/debian-base:latest  
    *** open logfile  
    *** Run files in /etc/my_runonce/  
    *** Run files in /etc/my_runalways/  
    *** Booting supervisor daemon...  
    *** Supervisor started as PID 6  
    2017-12-27 01:33:15,975 CRIT Set uid to user 0  
    *** Started processes via Supervisor......  
    crond                            RUNNING   pid 10, uptime 0:00:03  
    syslog-ng                        RUNNING   pid 9, uptime 0:00:03  

Press the Ctrl/C combination and the container should exit, something similar to  

    *** Shutting down supervisor daemon (PID 6)...  
    sh: 1: ps: not found  
    *** Killing all processes...  

______  
### locale  
The following locale is automatically created in the image:  

    locale-gen en_US
    update-locale LANG=C.UTF-8 LC_MESSAGES=POSIX  
  
This setting may be changed in the Dockerfile (using the RUN command) when building a new container from the **ewsdocker/debian-base** image. 
>>>>>>> branch 'master' of https://github.com/ewsdocker/debian-base.wiki.git

------
### License
The ewsdocker/debian-base release conforms to the terms of the [nimmis/docker-ubuntu](https://github.com/nimmis/docker-ubuntu) license.
____

*2018-04-17. Jay Wheeler @ EarthWalkSoftware*
