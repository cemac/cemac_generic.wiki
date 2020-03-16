<div align="center">
<a href="https://www.cemac.leeds.ac.uk/">
  <img src="https://github.com/cemac/cemac_generic/blob/master/Images/cemac.png"></a>
  <br>
</div>

# Remote access notes

There are many different ways to various systems and services remotely, and these notes aim to help cover some of them ...

None of these systems are maintained by CEMAC, and though we may be able to advise / assist with remote connections, we probably won't be able to do anything if these systems break!

### Content

* [Email](#email)
* [VPN](#vpn)
* [SSH](#ssh)


## Email

The University of Leeds email system is hosted by Microsoft's Office365 service. The University of Leeds IT documentation provides information for connecting from various mail clients and devices [here](https://it.leeds.ac.uk/it?id=kb_category&kb_category=69306b68db7ffbc48b6583305b9619e8&spa=1).

The Office365 web interface can be accessed at [https://office365.leeds.ac.uk](https://office365.leeds.ac.uk).

Imap server details:

|||
| --- | --- |
| **Server Name** | outlook.office365.com |
| **Port** | 993 |
| **Connection Security** | SSL/TLS |
| **Authentication Method** | Username and Password |
| **Username** | username@leeds.ac.uk |

SMTP Server details

|||
| --- | --- |
| **Server Name** |	smtp.office365.com |
| **Port** | 587 |
| **Connection Security** |	TLS |
| **Authentication Method** | Username and Password |
| **Username** | username@leeds.ac.uk |


## VPN

The University provides a service via a Juniper VPN device. Once connected to the University VPN, various on campus system can be accessed via the VPN connection.

The University of Leeds IT documentation regarding the VPN can be found [here](https://leeds.service-now.com/it?id=kb_category&kb_category=75ff1368db7ffbc48b6583305b961977)

There is a limit to the number of simultaneous connections which can be made to the University VPN, so when there are times when a large number of people may be working remotely, this limit may be reached and a conneciton will not be possible. It is good practice to make sure the connecting to the VPN is closed when not in use, and this will also help to avoid using licenses unnecessarily.

If using a Linux system, the OpenConnect software can be used to connect to the VPN, and this is available in the standard repositories for most Linux distributions, for example:

Most Linux distributions will have OpenConnect packages available in their standard repositories. Installation will vary depending on distribution, for example:

dnf package manger:

```
sudo dnf install openconnect
```

yum package manager:

```
sudo yum install openconnect
```

apt package manager:

```
sudo apt-get install openconnect
```

pacman package manager:

```
sudo pacman -S openconnect
```

Once the OpenConnect software is installed, a connection to the University VPN can be made from a shell. `sudo` privileges are required:

```
sudo openconnect -u username --juniper vpn.leeds.ac.uk
```

Replace `username` as appropriate.

There will be some informational output as the connection is made, and a prompt for the Leeds password will be presented. The connection to the University VPN should then complete, but the process will remain in the foreground until the connection is broken.

To break the connection from the VPN, press **Ctrl**+**C** in the shell.

## SSH

### Centrally provided Linux systems accessible via SSH

There is a centrally provided system named `remote-access.leeds.ac.uk`, which can be connected to via SSH by (I _think_) anyone with a University of Leeds username and password.

The `remote-access` system is intended only to be used as a gateway to connect on to other systems in the University, and does not have access to any networked storage.

The Earth and Environment systems which will be accessible from `remote-access` are:

* `see-gw-01` (Staff and postgraduate students)
* `foe-linux`

Connecting to `foe-linux` name (e.g. `ssh foe-linux`) will open a session on one of these machines, which can also be connected to directly:

* `foe-linux-01`
* `foe-linux-02`
* `foe-linux-03`
* `foe-linux-04`

### Earth and Environment Linux systems accessible via SSH

The following Linux systems within Earth and Environment are accessible via SSH from outside the University network:

* `see-gw-01`
* `foe-linux-01`

SSH access to these systems from outside the University network is available only to those usernames for which access has been requested.

SSH access to these systems can be requested by contacting the central IT support folks.










