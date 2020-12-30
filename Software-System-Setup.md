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

### Mount Samba Share on Raspberry Pi

Package `cifs-utils` needs to be installed:\
`apt install cifs-utils`

`/etc/fstab` entry to mount samba share on boot:\
`//phenopipe_host/image_share/ /path/to/mount_point cifs uid=pi,gid=pi,rw,credentials=/path/to/credentials 0 0`


## Install and Configure phenopipe-web Software

For installing some of the python module prerequisites the development tool chain is needed:\
`yum groupinstall "Development Tools"`

`yum install centos-release-scl`\
`yum install rh-python36`

`yum install libffi-devel.x86_64`

`yum install httpd.x86_64`\
`yum install python3-mod_wsgi.x86_64`\
`yum install openldap-servers.x86_64`\
`yum install postgresql-server.x86_64`

`yum install epel-release`\
`yum install redis`


Install a few tools for convenience:\
`yum install vim-enhanced.x86_64 screen.x86_64 mc.x86_64 gpm.x86_64`

## Setup Apache with `mod_wsgi`

To test the working of Apache together with a wsgi application, we set up a trivial Flask app.

Create a virtual environment for the application:\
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

sys.path.append('/home/PMI/py3envs/phenopipe-web')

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
