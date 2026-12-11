# Centralized Web Authentication with OpenLDAP and Apache

A small infrastructure lab that puts an Apache-protected area behind an **OpenLDAP** directory. Users log in with their directory credentials and access is granted only to members of a specific LDAP group. The whole environment runs on three Debian 12 virtual machines managed with **Vagrant**.

## Architecture

| VM | Hostname | IP | Role |
| --- | --- | --- | --- |
| `dns` | dns.blas.test | 192.168.57.5 | Name resolution for the `blas.test` zone |
| `negocio` | negocio.blas.test | 192.168.57.7 | Apache web server with `mod_authnz_ldap` |
| `ldap` | ldap.blas.test | 192.168.57.8 | OpenLDAP (`slapd`) directory, base `dc=blas,dc=test` |

```
  browser ──HTTP Basic──▶ Apache (negocio) ──bind as ldap-reader──▶ OpenLDAP (ldap)
                              │                                        │
                              └── /privado ◀── 200 if uid ∈ webusers ──┘
```

## Directory layout

```
dc=blas,dc=test
├── cn=ldap-reader                 read-only service account for Apache
├── ou=Usuarios
│   └── uid=jdoe                   inetOrgPerson + posixAccount
└── ou=Grupos
    └── cn=webusers                posixGroup (gid 2000), memberUid: jdoe
```

Passwords are stored as salted SHA hashes generated with `slappasswd`.

## How the authentication works

1. Apache receives a request for `/privado` and asks for HTTP Basic credentials.
2. It binds to the directory as `cn=ldap-reader` (least privilege, read only) and searches `ou=Usuarios` for the `uid`, restricted to `inetOrgPerson` entries.
3. It re-binds as the user found to verify the password.
4. It checks group membership by username (`memberUid`, `AuthLDAPGroupAttributeIsDN off`) and only lets `webusers` in.

## Repository structure

```
.
├── Vagrantfile                       # three-VM lab definition
├── ldif/
│   ├── 01-organizational-units.ldif  # ou=Usuarios, ou=Grupos
│   ├── 02-users.ldif                 # uid=jdoe
│   ├── 03-groups.ldif                # cn=webusers
│   └── 04-ldap-reader.ldif           # Apache bind account
├── apache/
│   └── ldap-auth.conf.example        # protected location, password redacted
└── docs/
    └── screenshots.pdf               # step-by-step evidence of the setup
```

## Getting started

Requirements: [Vagrant](https://www.vagrantup.com/) and VirtualBox.

```bash
git clone https://github.com/sitowork07/LDAP-Web-Authentication.git
cd LDAP-Web-Authentication
vagrant up
```

On the `ldap` VM, install `slapd` and `ldap-utils`, set the base DN to `dc=blas,dc=test` and load the entries in order:

```bash
for f in /vagrant/ldif/*.ldif; do
  ldapadd -x -D "cn=admin,dc=blas,dc=test" -W -f "$f"
done
```

On the `negocio` VM, copy `apache/ldap-auth.conf.example` to `/etc/apache2/conf-available/ldap-auth.conf`, set the real bind password and enable it:

```bash
sudo a2enmod authnz_ldap
sudo a2enconf ldap-auth
sudo systemctl reload apache2
```

## Testing

```bash
ldapwhoami -x -H ldap://192.168.57.8 -D "uid=jdoe,ou=Usuarios,dc=blas,dc=test" -W

curl -u jdoe:<password>  -I http://192.168.57.7/privado/   # 200 OK
curl -u jdoe:wrong       -I http://192.168.57.7/privado/   # 401 Unauthorized
```

## Security notes

This is a lab setup: traffic between Apache and the directory is unencrypted. In production you would use LDAPS or StartTLS, serve the site over HTTPS and keep the bind password in a secrets store.

## Author

**Blas Vilar Martín** · [GitHub](https://github.com/sitowork07) · blasvilarm@gmail.com
