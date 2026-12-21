```{tags}
Index,
Authentication
```

(identity-management)=
# Enterprise identity management on Ubuntu

Enterprise environments often centralize user accounts and authentication. This section details the main directory and authentication services in Ubuntu.

## OpenLDAP

OpenLDAP is an open-source directory service for storing and managing user, group, and resource information.

:::{toctree}
:maxdepth: 1

openldap/index
:::

## Kerberos

Kerberos is a network authentication protocol that uses tickets to authenticate users and services securely across a network.

:::{toctree}
:maxdepth: 1

kerberos/index
:::

## Network user authentication

SSSD connects remote identity providers such as Active Directory, LDAP and Kerberos.

:::{toctree}
:maxdepth: 1

sssd/index
:::
