Disclaimer: I copied most of this tutorial from [Bazarr](https://github.com/morpheus65535/bazarr/wiki/Installation-FreeBSD). So all credits for this guide go to the creator/developer of Bazarr.

## Installing Addarr on FreeBSD
* Install the required software `pkg update && pkg install git python36 py36-pip`
* You can check if Python and Pip are installed correctly with these commands: `python --version` `which pip-3.6`
* `cd /usr/local`
* Clone the repository using `git clone https://github.com/Waterboy1602/Addarr.git` (this will download the files to /usr/local/Addarr)
* `cd Addarr`
* Rename `config_example.yaml` to `config.yaml` and edit the file to your configuration
* Install Python requirements using `pip install -r requirements.txt --upgrade`
* Check if it works with `python3.6 addarr.py`. You should see _Start chatting with Addarr in Telegram_

## Starting on boot
* `nano /usr/local/etc/rc.d/addarr`

* Enter this:
```
#!/bin/sh
#set -x
#set -v

#
# PROVIDE: addarr
# REQUIRE: networking
# KEYWORD:

. /etc/rc.subr

name="addarr"
rcvar="addarr_enable"
addarr_dir="/usr/local/addarr/addarr.py"
addarr_user=root

start_cmd="addarr_start"

addarr_start(){
        /usr/sbin/daemon -r -f -u $addarr_user /usr/local/bin/python3.6 $addarr_dir
}

load_rc_config $name
: ${addarr_enable:=no}

run_rc_command "$1"
```
* Save and exit (ctrl+x -> y -> enter)
* Make the file executable `chmod +x /usr/local/etc/rc.d/addarr`
* `sysrc "bazarr_enable=YES"`
* Reboot