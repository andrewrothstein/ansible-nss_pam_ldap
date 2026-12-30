andrewrothstein.nss-pam-ldap
============================
![Build Status](https://github.com/andrewrothstein/ansible-nss-ldap-pam/actions/workflows/build.yml/badge.svg)

Installs packages to allow for setting up NSS with LDAP.

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.nss_pam_ldap
  src: https://github.com/andrewrothstein/ansible-nss_pam_ldap.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-nss_pam_ldap/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.nss_pam_ldap
```

Either way, the roles this one depends on are installed from git at the commits pinned in [meta/requirements.yml](meta/requirements.yml).

Requirements
------------

See [meta/main.yml]

Role Variables
--------------

See [defaults/main.yml]

Dependencies
------------

See [meta/main.yml]

Example Playbook
----------------

    - hosts: servers
      roles:
         - andrewrothstein.nss-pam-ldap

License
-------

MIT

Author Information
------------------

Andrew Rothstein andrew.rothstein@gmail.com
