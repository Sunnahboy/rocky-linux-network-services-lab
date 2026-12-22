# System and Network Administration (SNA) Assignment
<img width="683" height="353" alt="image" src="https://github.com/user-attachments/assets/0bef8735-6998-4dc6-bab7-ffdcd6a629db" />

A step-by-step documentation of setting up, configuring, and testing core Linux network services in a virtualized lab environment using **Rocky Linux 9** (Server) and **Ubuntu** (Client) on **VirtualBox**.

## Lab Environment
- **Hypervisor:** Oracle VirtualBox
- **Server:** Rocky Linux 9
- **Client:** Ubuntu Linux
- **Testing Tools:** Thunderbird, `dig`/`nslookup`, browser, terminal utilities

## What's Covered

1. **Virtual Machine Setup** — Downloading/installing VirtualBox, creating the Rocky Linux server and Ubuntu client VMs, network configuration, snapshots, and cloning.
2. **DNS Server (BIND)** — Installing BIND on Rocky Linux, configuring forward and reverse lookup zones, and verifying resolution from both server and client.
3. **DHCP Server (`dhcpd`)** — Configuring VirtualBox networking, setting up automatic IP leasing (UDP ports 67/68), verifying client IP assignment, and troubleshooting startup failures.
4. **Email Server (Postfix & Dovecot)** — Installing and configuring SMTP (Postfix) and IMAP/POP3 with SASL authentication (Dovecot), opening firewall ports (25, 143), creating mail accounts, and testing via Thunderbird.
5. **Web Server (Apache `httpd`)** — Installing and enabling Apache, firewall configuration, and setting up/testing a virtual host.
6. **SSL/TLS Encryption** — Generating SSL certificates and securing both Postfix and Apache, including certificate verification and troubleshooting key/restart errors.
7. **Additional Services**
   - **ACL (Access Control Lists)** for granular file permissions.
   - **OpenLDAP** directory server setup and client testing on Ubuntu.
   - **PostfixAdmin** with MariaDB and PHP for managing virtual mail domains and users, integrated with Postfix and Dovecot.
8. **Troubleshooting & Errors** — Key errors encountered during setup (e.g., `dhcpd` failure, `httpd` restart errors, TLS key loading issues, SMTP connection refused) and how they were resolved.

## Repository Contents
- [Full Documentation (Google Docs)](https://docs.google.com/document/d/1d0xfZ4WOkEB1PRxK9vIgxWlP0S5XWfLVyoVomDAGTGk/edit?usp=sharing) 

## Notes
This guide is intended as a lab/assignment reference. Remember to update IP addresses, hostnames, and credentials to match your own local environment before reproducing the steps.
