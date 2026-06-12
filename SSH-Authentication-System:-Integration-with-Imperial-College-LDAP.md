1\. System Overview
-------------------

To integrate LDAP authentication, one can use **SSSD (System Security Services Daemon)** to federate authentication.

Instead of generating local system passwords or managing complex SSH public/private key pairs for every client, users authenticate securely using their standard **Imperial College London network credentials**.

```
                           [ Secure SSH Session ]
                                     │
                                     ▼
   [ Client Laptop ] ──(Password)──► [ Target Server (PAM/SSSD) ]
                                             │
                                   (Encrypted LDAPS:636)
                                             │
                                             ▼
                             [ Imperial College Unix LDAP ]
```

### Key Operational Benefits:

*   **Zero Credential Maintenance:** There are no local passwords or SSH keys to collect, store, rotate, or leak.
*   **Instant Offboarding:** When a client’s account is deactivated or suspended by Imperial College IT, their access to this server is revoked instantly in real-time.
*   **Local Workspace Automation:** User accounts do not need to be manually created on this machine. SSSD dynamically provisions system spaces upon a successful password match.

2\. Steps to enable sssd
----------------------------------
The following steps are presented to enable LDAP authentication with SSSD. 
* First, install required packages
```
sudo apt update
sudo apt install sssd sssd-tools libnss-sss libpam-sss ldap-utils -y
```

* Enable keyboard interactive authentication for ssh. Add this line in file (create it if not exist) `/etc/ssh/sshd_config.d/sssd.conf`
```
KbdInteractiveAuthentication yes
```

* Restart sshd daemon
```
sudo systemctl restart sshd
```

* Configure sssd at `/etc/sssd/sssd.conf`
```
[sssd]
services = nss, pam
domains = imperial.ac.uk
config_file_version = 2

[nss]
homedir_substring = /home

[pam]

[domain/imperial.ac.uk]
id_provider = ldap
auth_provider = ldap

ldap_uri = ldaps://unixldap.cc.ic.ac.uk:636
ldap_search_base = ou=People,ou=everyone,dc=ic,dc=ac,dc=uk
ldap_tls_reqcert = allow

# User mappings
ldap_user_search_base = ou=People,ou=everyone,dc=ic,dc=ac,dc=uk
ldap_user_object_class = posixAccount
ldap_user_name = uid
ldap_user_uid_number = uidNumber
ldap_user_gid_number = gidNumber
ldap_user_home_directory = homeDirectory
ldap_user_shell = loginShell

# Turn on local caching so the server remembers user IDs
cache_credentials = True
```
* Make sure to harden the config file
```
sudo chown root:root /etc/sssd/sssd.conf 
sudo chmod 600 /etc/sssd/sssd.conf
```

* Start sssd
```
sudo systemctl start sssd
sudo systemctl enable sssd
```

* Finally, make sure to enable home directory creation
```
sudo pam-auth-update --enable mkhomedir
```

* After this, user can ssh with `ssh <username>@<server-hostname-or-ip>`


3\. Administrative Cheat Sheet
------------------------------

### Verifying a Client Record Natively

To test if SSSD is successfully communicating with the Imperial directory without executing an active login, run:

```
getent passwd <username>
```

_Example Output:_

```
dh320:*:1522201:7700:Kuan-Lin Huang:/home/dh320:/bin/bash
```

### Managing the System Services

If configurations are modified, restart the respective daemons using these commands:

```
# Restart the authentication routing service
sudo systemctl restart sssd

# Clear local cache memory for a specific user to force a fresh lookup
sudo sss_cache -u <username>
```