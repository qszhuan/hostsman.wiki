# HOSTE

## INSTALLATION

``` pip install hoste ```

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
➜  ~ hoste -c localhost
# Search result:
127.0.0.1      	localhost
::1             localhost
fe80::1%lo0    	localhost
`````

Check multiple hostnames:

`````sh
➜  ~ hoste -c localhost my.local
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
127.0.0.1      	local.test
`````

Insert hostname with ip:

```sh
➜  ~ sudo hoste -i local.test2:192.168.1.12
# Insert mapping:
> inserted local.test2:192.168.1.12
```

Insert multiple hostname:ips:

```sh
➜  ~ sudo hoste -i local.a.com:192.168.1.12 local.b.com
# Insert mapping:
> inserted local.a.com:192.168.1.12
> inserted local.b.com
```


## DELETE

Remove hostname from `hosts` file

```sh
➜  ~ sudo hoste -r local.test
# Remove mapping:
## removed local.test, backup file: /etc/hosts-2016.10.01.14.00.14.383917
```

**For every remove operation, if the hostname to be removed can be found in the hosts file, a backup file will be created before the removal operation. **
