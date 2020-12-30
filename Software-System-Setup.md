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
