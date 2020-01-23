Disclaimer: I copied most of this tutorial from [Bazarr](https://github.com/morpheus65535/bazarr/wiki/Installation-Running-from-Source). So all credits for this guide go to the creator/developer of Bazarr.

## Clone Addarr repository
* (Ubuntu/Debian) Install [GIT](http://git-scm.com/) with `apt-get install git-core python3-pip`
* (Fedora/CentOS) Install [GIT](http://git-scm.com/) with `yum install git python3-pip`
* (Raspbian and maybe other ARM based distro) Install python3-dev with `apt-get install libxml2-dev libxslt1-dev python3-libxml2 python3-lxml unrar-free`
* Upgrade Python to version 3.6 or greater.
* `cd` to the folder of your choosing.
* Run `git clone https://github.com/Waterboy1602/Addarr.git`.
* Install Python requirements using `pip install -r requirements.txt`.
    * (Raspbian) Don't worry about `lxml` not being installed at this step, you have installed the module through `apt-get` anyway.
* You can now start addarr via `python addarr.py` to start Addarr.

## Autostart for Debian/Ubuntu
### systemd 
This is a systemd service file created by users in a guide of [Bazarr](https://github.com/morpheus65535/bazarr/wiki/systemd-service-file-for-Debian-Ubuntu). It assumes you've installed Addarr in `/opt/addarr`.

You have to create a `addarr.service` file in `/etc/systemd/system` that would contain the following text:
```
[Unit]
Description=Bazarr Daemon
After=syslog.target network.target
# After=syslog.target network.target sonarr.service radarr.service

[Service]
WorkingDirectory=/opt/bazarr/
User=your_user(username of your choice)
Group=your_group(group of your choice)
UMask=0002
Restart=on-failure
RestartSec=5
Type=simple
ExecStart=/usr/bin/python /opt/bazarr/bazarr.py
KillSignal=SIGINT
TimeoutStopSec=20
SyslogIdentifier=bazarr
ExecStartPre=/bin/sleep 30

[Install]
WantedBy=multi-user.target
```
Then you need to enable the service using `sudo systemctl enable addarr`