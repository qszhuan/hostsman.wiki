# HOSTE
Welcome to the hoste wiki!

## USAGE (-h, --help, or empty)

`````ruby
usage: hoste [-h] [-l | -c HOSTNAME [HOSTNAME ...] | -i HOSTNAME[:IP]
             [HOSTNAME[:IP] ...] | -r HOSTNAME [HOSTNAME ...]]

Add, remove or list mappings in hosts file

optional arguments:
  -h, --help            Show this help message and exit
  -l, --list            Show the content of hosts file
  -c HOSTNAME [HOSTNAME ...], --check HOSTNAME [HOSTNAME ...]
                        Check if the host name existed in the host file
  -i HOSTNAME[:IP] [HOSTNAME[:IP] ...], --insert HOSTNAME[:IP] [HOSTNAME[:IP] ...]
                        Insert HOSTNAME[:IP] mappings
  -r HOSTNAME [HOSTNAME ...], --remove HOSTNAME [HOSTNAME ...]
                        Remove mapping for HOSTNAME from hosts file.
`````

## LIST (-h, --list)

Run `hoste -l`, get the output:

``````sh
(pypi) ➜  hoste git:(master) hoste -l
##
# Host Database
#
# localhost is used to configure the loopback interface
# when the system is booting.  Do not change this entry.
##
127.0.0.1      	localhost
255.255.255.255	broadcasthost
::1             localhost
fe80::1%lo0    	localhost
``````

## CHECK (-c --check)

Check one hostname:

`````sh
(pypi) ➜  hoste git:(master) hoste -c localhost
# Search result:
127.0.0.1      	localhost
::1             localhost
fe80::1%lo0    	localhost
`````

Check multiple hostnames:

`````sh
(pypi) ➜  hoste git:(master) ✗ hoste -c localhost my.local
# Search result:
127.0.0.1      	localhost
::1             localhost
fe80::1%lo0    	localhost
127.0.0.1      	my.local
`````

## INSERT (-i, --insert)

Insert hostname with default ip(127.0.0.1):

`````sh
➜  ~ sudo hoste -i local.test
# Insert mapping:
> inserted local.test
➜  ~ hoste -l
##
# Host Database
#
# localhost is used to configure the loopback interface
# when the system is booting.  Do not change this entry.
##
127.0.0.1      	localhost
255.255.255.255	broadcasthost
::1             localhost
fe80::1%lo0    	localhost
127.0.0.1      	my.local
127.0.0.1      	my.local2
192.1.1.3      	my.local3
127.0.0.1      	local.test
➜  ~
`````
