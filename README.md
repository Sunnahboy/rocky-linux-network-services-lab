
# Rocky Linux Network Services Lab

A step-by-step documentation of setting up, configuring, and testing core Linux network services in a virtualized lab environment using **Rocky Linux 9** (Server) and **Ubuntu** (Client) on **VirtualBox**.


<img width="607" height="297" alt="image" src="https://github.com/user-attachments/assets/7025bd16-c1bd-4d2d-8ed8-7f172f876685" />


## Lab Environment
* **Hypervisor:** Oracle VirtualBox
* **Server:** Rocky Linux 9
* **Client:** Ubuntu Linux
* **Testing Tools:** Thunderbird, `dig`/`nslookup`, browser, and terminal utilities

## What Is Covered

**Virtual Machine Setup.** Installed VirtualBox and built both the Rocky Linux server and Ubuntu client VMs, complete with network configuration, snapshots, and cloning.

**DNS Server (BIND).** Deployed BIND on Rocky Linux with forward and reverse lookup zones, then verified name resolution across both the server and client.

**DHCP Server (`dhcpd`).** Configured VirtualBox networking to handle automatic IP leasing over UDP ports 67 and 68, confirmed client IP assignments, and resolved service startup failures.

**Email Server (Postfix & Dovecot).** Set up SMTP through Postfix alongside IMAP and POP3 with SASL authentication via Dovecot. Opened firewall ports 25 and 143, created mail accounts, and tested message delivery in Thunderbird.

**Web Server (Apache `httpd`).** Installed and enabled Apache, adjusted firewall rules, and configured a virtual host that was tested from both machines.

**SSL/TLS Encryption.** Generated SSL certificates to secure Postfix and Apache, verified the active certificates, and fixed key loading and service restart errors along the way.

**Additional Services.**
* Configured Access Control Lists (ACL) for granular file permissions.
* Deployed an OpenLDAP directory server on Rocky Linux and tested queries from Ubuntu.
* Installed PostfixAdmin with MariaDB and PHP to manage virtual mail domains and users, integrating it directly with Postfix and Dovecot.

**Troubleshooting & Errors.** Documented the real issues encountered during the build, including `dhcpd` startup failures, `httpd` restart errors, TLS key loading problems, and refused SMTP connections, along with the exact steps used to fix them.

## Documentation
* [Full Documentation (Google Docs)](https://docs.google.com/document/d/1d0xfZ4WOkEB1PRxK9vIgxWlP0S5XWfLVyoVomDAGTGk/edit?usp=sharing)

## Notes
This guide is intended as a lab reference. Update IP addresses, hostnames, and credentials to match your own local environment before reproducing the steps.
