We are going to setup rutorrent and filemanager plugins on a Raspberry Pi 4 using docker and the rutorrent-dock project

This guide was written using the ARM based image for [Rasperry Pi4 from Kali Linux](https://www.kali.org/docs/arm/raspberry-pi-4/) but should apply for any Debian based distro.

#### 1. Checking your local setup

This guide assumes you already have:
- setup your system's clock date and time properly or you will encounter errors related to ssl certificates, see: `timedatectl set-time `
- installed Docker CE and docker is working from a non root account, if not check out these resources before going any further: https://docs.docker.com/engine/install/debian/ and https://www.kali.org/docs/containers/installing-docker-on-kali/
- installed `docker-compose`, if not install it using pip: 
```
sudo pip3 install docker-compose
``` 
See: https://docs.docker.com/compose/install/#install-using-pip
 
#### 2. Setting up the rutorrent-dock project locally
We are going to use the master branch from the project repository, but using a tag release is recommended
``` shell
kali@kali:~$  git clone https://github.com/nelu/rutorrent-dock.git && cd rutorrent-dock \
 && chown 1000:1000 -R ./bt && chown -R 775 ./bt
Cloning into 'rutorrent-dock'...
remote: Enumerating objects: 277, done.
remote: Counting objects: 100% (277/277), done.
remote: Compressing objects: 100% (177/177), done.
remote: Total 277 (delta 134), reused 126 (delta 49), pack-reused 0
Receiving objects: 100% (277/277), 41.96 KiB | 530.00 KiB/s, done.
Resolving deltas: 100% (134/134), done.
kali@kali:~/rutorrent-dock$
```
Now we have a copy of the project repository and proper permissions set for `./bt` directory

#### 3. Running the latest version of ruTorrent and filemanager plugins

We are going to use `docker-compose` to fetch the latest version of rtorrent, ruTorrent and filemanager plugins, then start the containers for rtorrent and ruTorrent web ui:

```shell
kali@kali:~/rutorrent-dock$ docker-compose pull && docker-compose up
Pulling web      ... done
Pulling rtorrent ... done
Creating network "rutorrent-dock_default" with the default driver
Creating rutorrent-dock_web_1 ... done
Creating rutorrent-dock_rtorrent_1 ... done
Attaching to rutorrent-dock_web_1, rutorrent-dock_rtorrent_1
web_1       | AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 172.200.23.2. Set the 'ServerName' directive globally to suppress this message
web_1       | AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 172.200.23.2. Set the 'ServerName' directive globally to suppress this message
web_1       | [Mon Jan 24 18:36:11.249255 2022] [mpm_prefork:notice] [pid 9] AH00163: Apache/2.4.51 (Debian) PHP/7.4.27 configured -- resuming normal operations
web_1       | [Mon Jan 24 18:36:11.249399 2022] [core:notice] [pid 9] AH00094: Command line: 'apache2 -D FOREGROUND'

```
If everything went ok, ruTorrent should be accessible at ```http://localhost/``` with the basic minimal setup

#### 4. Configuration for your rutorrent-dock setup
By default all downloads are stored `./bt/data/downloads` directory and the persistent data is stored inside `./bt` dir.

You can edit these paths and more in  the `.env` configuration file. See the project [README](https://github.com/nelu/rutorrent-dock/blob/master/README.md) for more configuration options information
