Ansible Role: amazon-ssm
========================

[![molecule](https://github.com/diodonfrost/ansible-role-amazon-ssm/workflows/molecule/badge.svg)](https://github.com/diodonfrost/ansible-role-amazon-ssm/actions)
[![Ansible Galaxy](https://img.shields.io/badge/galaxy-diodonfrost.amazon_ssm-660198.svg)](https://galaxy.ansible.com/diodonfrost/amazon_ssm)

This role installs the AWS Systems Manager agent (amazon-ssm-agent) on your
target host.

Requirements
------------

This role requires ansible-core 2.19 or later and the `community.general` and
`ansible.windows` collections:

```shell
ansible-galaxy collection install community.general ansible.windows
```

Role Variables
--------------

Available variables are listed below, along with default values (see `defaults/main.yml`):
```yaml
---
# defaults file for ansible-role-amazon-ssm

# Enable or disable sudo access for ssm-user on Linux instances
amazon_ssm_allow_sudo: "{{ allow_sudo }}"

# (Optional) Setup activation id, used with on-premise instances
amazon_ssm_activation_id: "{{ activation_id }}"

# (Optional) Setup activation code, used with on-premise instances
amazon_ssm_activation_code: "{{ activation_code }}"

# (Optional) Setup aws region, used with on-premise instances
amazon_ssm_aws_region: "{{ aws_region }}"

# Configure SSM Agent to communicate through an http and/or https proxy
amazon_ssm_http_proxy_url: "{{ http_proxy_url }}"
amazon_ssm_https_proxy_url: "{{ https_proxy_url }}"

# Deprecated, use amazon_ssm_allow_sudo instead
allow_sudo: true

# Deprecated, use amazon_ssm_activation_id instead
activation_id:

# Deprecated, use amazon_ssm_activation_code instead
activation_code:

# Deprecated, use amazon_ssm_aws_region instead
aws_region:

# Deprecated, use amazon_ssm_http_proxy_url instead
http_proxy_url:

# Deprecated, use amazon_ssm_https_proxy_url instead
https_proxy_url:
```

Dependencies
------------

None.

Example Playbook
----------------

This is a sample playbook file for deploying the Ansible Galaxy
role in a localhost and installing latest amazon-ssm version.

```yaml
---
- hosts: localhost
  become: true
  roles:
    - role: diodonfrost.amazon_ssm
```

Remove sudo access to the ssm-user account on Linux instances
```yaml
---
- hosts: localhost
  become: true
  roles:
    - role: diodonfrost.amazon_ssm
      vars:
        amazon_ssm_allow_sudo: false
```

Register an on-premise instance with a hybrid activation
```yaml
---
- hosts: localhost
  become: true
  roles:
    - role: diodonfrost.amazon_ssm
      vars:
        amazon_ssm_activation_id: "{{ vault_ssm_activation_id }}"
        amazon_ssm_activation_code: "{{ vault_ssm_activation_code }}"
        amazon_ssm_aws_region: eu-west-1
```

Configure SSM Agent to use a proxy on Linux and Windows instances
```yaml
---
- hosts: localhost
  become: true
  roles:
    - role: diodonfrost.amazon_ssm
      vars:
        amazon_ssm_http_proxy_url: http://proxy.example.com:3128
        amazon_ssm_https_proxy_url: http://proxy.example.com:3128
```

Local Testing
-------------

This project uses [Molecule](http://molecule.readthedocs.io/) to aid in the
development and testing.

To develop or test you'll need to have installed the following:

* Linux (e.g. [Ubuntu](http://www.ubuntu.com/))
* [Docker](https://www.docker.com/)
* [Python](https://www.python.org/) (including python-pip)
* [Ansible](https://www.ansible.com/)
* [Molecule](http://molecule.readthedocs.io/)
* [Libvirt](https://libvirt.org/) (windows test only)
* [Virtualbox](https://www.virtualbox.org/) (macos test only)
* [Vagrant](https://www.vagrantup.com/downloads.html) (windows and macos tests only)

### Testing with Docker ###

```shell
# Install requirements
pip install -r requirements-dev.txt

# Test role on Ubuntu 24.04
molecule test

# Test role on Ubuntu 26.04
image=ansible-ubuntu:26.04 molecule test

# Test role on Rocky Linux 9
image=ansible-rockylinux:9 molecule test
```

### Testing with Vagrant ###

```shell
# Test role on Windows
molecule test -s windows

# Test role on Macos
molecule test -s macos
```

License
-------

Apache 2

Author Information
------------------

This role was created in 2019 by diodonfrost.
