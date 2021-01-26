# Software System Setup

## Phenoboxes Raspberry Pi Setup

For the Phenobox to work, a server system additionally is needed. The Gregor-Mendel-Institut proposes a CentOS7 Linux system (end-of-life: 30 June 2024), so this is used here.

The server needs to offer a network share to allow the Raspberry Pi's phenobox software to transfer the images it takes, to the processing pipe line.\
This network sharing is done by a samba share (The Gregor-Mendel-Institut's docu mentions NFS, but this was probably abandoned at some time).

### Setup Samba Share on Server

`yum install samba samba-client samba-common`

`yum install cifs-utils`

A complication for setting up shares and other networking facilities is the use of SElinux on CentOS.\
To analyze the restrictions imposed, SElinux may be set to "Permissive" mode where policy violations are logged but not prevented:\
`setenforce Permissive`

Proper policies should be set on the affected files and directories and mode set back to "Enforcing" after having determined what is needed:\
`setenforce Enforcing`

### Configure SELinux for the Shared Directory

Set the `samba_share_t` context on the directory to share: \
`semanage fcontext -a -t samba_share_t '</path/to/shared/directory>(/.*)?'` \
`restorecon -R -v </path/to/shared/directory>`

see: [selinuxproject.org: SambaRecipes](https://selinuxproject.org/page/SambaRecipes)


### Mount Samba Share on Raspberry Pi

Package `cifs-utils` needs to be installed:\
`apt install cifs-utils`

`/etc/fstab` entry to mount samba share on boot:\
`//phenopipe_host/image_share/ /path/to/mount_point cifs uid=pi,gid=pi,rw,credentials=/path/to/credentials 0 0`

The above `/etc/fstab`-entry makes a `mount -a`-command work but does not work for automatic mount on boot.
The reason seems to be that the network must be functional at the time of mount which it isn't.

The easiest solution to that problem is to go into `raspi-config` and under the "Boot Options" menu, enable
the "Wait for network at boot" option (see [AskUbuntu: CIFS mount through fstab not mounting at boot, answered by "Chris"](https://askubuntu.com/questions/399643/cifs-mount-through-fstab-not-mounting-at-boot#)

### Start phenobox software on boot

To run phenobox software as a service which gets automatically started, a `systemd` unit is created:

`systemctl edit --force --full phenobox.service` \
creates the unit and opens the text editor to be able to write down the configuration. \
The following unit configuration allows to manage the phenobx software as a service: 

```
[Unit]
Description=Phenobox standalone
After=network-online.target

[Service]
Type=idle
WorkingDirectory=<path to github repo>/PhenoBox-System/phenobox/phenobox_standalone
ExecStart=/usr/bin/python3 <path to github repo>/PhenoBox-System/phenobox/phenobox_standalone/phenobox_standalone.py production_config.ini
Restart=always
User=pi
Group=pi

[Install]
WantedBy=multi-user.target
```

`systemctl start phenobox.service` \
starts the service and \
`systemctl enable phenobox.service` \
makes the service to be started automatically at boot time.



## Install and Configure phenopipe-web Software

For installing some of the python module prerequisites the development tool chain is needed:\
`yum groupinstall "Development Tools"`

`yum install centos-release-scl`\
`yum install rh-python36`

`yum install libffi-devel.x86_64`\
`yum install libxml2-devel.x86_64`\
`yum install libxslt-devel.x86_64`\
`yum install libpqxx-devel.x86_64`\
`yum install openldap-devel.x86_64`

`yum install openldap-servers.x86_64`\
`yum install postgresql-server.x86_64`

`yum install epel-release`\
`yum install redis`


Install a few tools for convenience:\
`yum install vim-enhanced.x86_64 screen.x86_64 mc.x86_64 gpm.x86_64`

## Setup Apache with `mod_wsgi`

Install Apache and mod_wsgi in the python3 version:\
`yum install httpd.x86_64`\
`yum install python3-mod_wsgi.x86_64`\

To test the working of Apache together with a wsgi application, we set up a trivial Flask app.

Create a virtual environment for the application (further on called `/python3venvs`):\
`python3 -m venv /path/to/new/virtual/environment`

Change to the directory of that new environment and create a trivial Flask application `flask_hello.py`.
```
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello World!'

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=5000)
```

Create a `flask_hello.wsgi` file for that application:
```
import sys
if sys.version_info[0] < 3:       # require python3
 raise Exception("Python3 required! Current (wrong) version: '%s'" % sys.version_info)

sys.path.append('/python3venvs/phenopipe-web')

from flask_hello import app as application
```

Create `/etc/httpd/conf.d/flask_test.conf` with the following contents:

```
<VirtualHost *\>
    ServerName server_host
    ServerAdmin admin@subdomain.domain

    DocumentRoot /var/www/html

    WSGIDaemonProcess flaskapplication user=PMI group=PMI python-home=/python3venvs/phenopipe-web threads=5
    WSGIScriptAlias / /python3venvs/phenopipe-web/flask_hello.wsgi

    <Directory /python3venvs/phenopipe-web>
        WSGIProcessGroup flaskapplication
        WSGIApplicationGroup %{GLOBAL}
        AllowOverride none
        Require all granted
    </Directory>
</VirtualHost>
```

Comment out all lines in `/etc/httpd/conf.d/welcome.conf` to disable the default welcome page.

To start Apache web server:\
`systemctl start httpd`\
To enable start of Apache on boot:\
`systemctl enable httpd`

Now we may point the web browser to `http://server_host/` and a page showing "Hello World!" should be displayed.

### Setting up phenopipe-web

Copy the contents of the `phenopipe-web` directory over to the virtual environment directory.\
`cp -r path_to_github_clone/phenopipe-web/* /python3venvs`

In the active virtual environment setup before, install all the requirements using pip:\
`pip install -r requirements.txt`

`enum-0.4.6` fails to build here. with an error message:\
`AttributeError: module 'enum' has no attribute 'IntFlag'`\
The reason is not clear so far, none of the web search hits revealed anything helpful.
Nonetheless enum module is installed site wide if `rh-python36` is installed.
So, probably we don't need to install `enum-0.4.6`.\
`python-ldap-2.4.30` does not build as well, so I tried with current version 3.3.1.

Delete the following from `requirements.txt`:
```
enum==0.4.6                                                                                                   
enum34==1.1.6                                                                                                 
python-ldap==2.4.30
```

# Not Apache + mod_wsgi but `uwsgi`?

`systemctl stop httpd`\
`yum install uwsgi.x86_64`\
`yum install uwsgi-plugin-python36.x86_64`\
`yum install uwsgi-router-http.x86_64`\
`yum install mod_proxy_uwsgi.x86_64`

Apache may be used as a proxy in front of `uwsgi`:\
Make `mod_proxy_uwsgi` be loaded, add following line to `/etc/httpd/conf.modules.d/10-wsgi-python3.conf`:\
`LoadModule proxy_uwsgi_module modules/mod_proxy_uwsgi.so`

Change `/etc/httpd/conf.d/flask_test.conf` so it simply passes requests to `uwsgi`:
```
<VirtualHost *>
    ServerName server_host
    ServerAdmin admin@subdomain.domain

    DocumentRoot /var/www/html

    ProxyPass "/" "uwsgi://localhost:9090/"
</VirtualHost>
```

Here the command to run my trivial flask test app on `uwsgi`:\
`uwsgi --plugin python36,http --virtualenv /python3venvs/phenopipe-web --socket 127.0.0.1:9090 --wsgi-file flask_hello.py --callable app`


