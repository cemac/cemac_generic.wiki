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

If using a Linux system, the OpenConnect software can be used to connect to the VPN, and this is available in the standard repositories for most Linux distributions, for example:

Most Linux distributions will have OpenConnect packages available in their standard repositories. Installation will vary depending on distribution, for example:

* dnf package manger:

```
sudo dnf install openconnect
```

* yum package manager:

```
sudo yum install openconnect
```

* apt package manager:

```
sudo apt-get install openconnect
```

* pacman package manager:

```
sudo pacman -S openconnect
```













