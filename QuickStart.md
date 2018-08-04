### Quick Start

The information on this page has been designed to get the **ewsdocker/debian-base** container built as quickly as possible.  

____  

**ewsdocker/debian-base** is a version of the [nimmis/docker-ubuntu](https://github.com/nimmis/docker-ubuntu) docker image modified for use with **Debian 9**.  It adds several system utilities and libraries that are nominally required to properly utilize the **library/debian** docker image, and adds system initialization and supervisor functions for better control.  

A pre-made docker image of **ewsdocker/debian-base** is available from [ewsdocker/debian-base](https://hub.docker.com/r/ewsdocker/debian-base/) at [Docker Hub](https://hub.docker.com).  
______  

**Installing ewsdocker/debian-base**  

The following scripts will download the the selected **ewsdocker/debian-base** image, create a container, setup and populate the directory structures, create the run-time scripts, and install the application's desktop file(s).  

The <i>default</i> values will install all directories and contents in the <b>docker host</b> user's home directory (refer to <a href="#mapping">Mapping docker host resources to the docker container</a>, below).  

<dl>
 <dt>ewsdocker/debian-base:9.5.0</dt><dd>
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-base-9.5.0:/root \
               --name=debian-base-9.5.0 \
           ewsdocker/debian-base:9.5.0 lms-setup  

  </dd>
 </dt>
</dl>

Assuming the values shown above, the following table shows the mapping of the <i>docker host directories</i> to the corresponding <i>container volumes</i>:

<ul>
<table>
 <thead>
  <tr>
   <th>Container Volume</th>
   <th>Docker Host Directory</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>/userbin</td>
   <td>~/bin</td>
  </tr>
  <tr>
   <td>/usrlocal</td>
   <td>~/.local</td>
  </tr>
  <tr>
   <td>/conf</td>
   <td>~/.config/docker</td>
  </tr>
  <tr>
   <td>/root</td>
   <td>~/.config/docker/debian-base-9.5.0</td>
  </tr>
 </tbody>
</table>
</ul>
The following table shows the setting of container value(s):  
<ul>
<table>
 <thead>
  <tr>
   <th>Container Variable</th>
   <th>Suggested value</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>LMS_BASE</td>
   <td>set to same value as /usrlocal<br>&nbsp;&nbsp;(used only for <b>lms-setup</b>)</td>
  </tr>
 </tbody>
</table>
</ul>  

____  

**Running the installed scripts**

After running the above command script, and using the settings indicated, the docker host directories, mapped as shown in the above tables, will be configured as follows:
<ol>
 <li>the executable scripts have been copied to <b>~/bin</b>;</li>
 <li>the application desktop file(s) have been copied to <b>~/.local/share/applications</b>, and are availablie in any <i>task bar</i> menu;</li>
 <li>the associated <b>debian-base-"version"</b> executable script (shown below) will be found in <b>~/.local/bin</b>, and <i>should</i> be customized with proper local volume names;</li>
</ol> 

____  

**Executable scripts**  


<dl>
 <dt>ewsdocker/debian-base:9.5.0</dt><dd>
  
    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/source:/source \
               -v ${HOME}/workspace:/workspace \
               -v ${HOME}/git/ewsdocker:/project \
               -v ${HOME}/.config/docker/debian-base-9.5.0:/root \
               --name=debian-base-9.5.0 \
          ewsdocker/debian-base:9.5.0  

  </dd>
 </dt>
</dl>

____  


**Simple tests**  

**Test 1**  
Copy the docker command above (**Creating a container**) and paste it into a docker host command line to create a temporary docker container named *base*.  The docker container will display it's startup status, something like this:  

    docker run -it --rm --name=base ewsdocker/debian-base:9.5.0  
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

**locale**  

The following locale is automatically created in the image:  

    locale-gen en_US
    update-locale LANG=C.UTF-8 LC_MESSAGES=POSIX  
  
This setting may be changed in the Dockerfile (using the RUN command) when building a new container from the **ewsdocker/debian-base** image. 

------

**Packages**  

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

**Documentation**  

Documentation for this docker image is provided by the original [nimmis/docker-ubuntu](https://github.com/nimmis/docker-ubuntu) docker image documentation at https://github.com/nimmis/docker-ubuntu.  

When following the narrative, replace [nimmis/docker-ubuntu](https://github.com/nimmis/docker-ubuntu) with **ewsdocker/debian-base**, and **ubuntu** with **debian**.  The provided functions and utilities are identical to the original image, except that they are being run under **Debian**.  

____

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-base/wiki/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Bleeding-edge Testing](https://github.com/ewsdocker/debian-base/wiki/EdgeTesting)  
