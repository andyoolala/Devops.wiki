## Main Program (RHEL 8)
1. using pip
```bash
$> sudo yum install epel-release
$> sudo yum install python3-pip
$> sudo pip3 install --upgrade setuptools
$> sudo pip3 install --upgrade pip
$> sudo pip3 install ansible
Successfully installed MarkupSafe-2.0.1 ansible-4.10.0 ansible-core-2.11.12 cffi-1.15.1 cryptography-40.0.2 jinja2-3.0.3 packaging-21.3 pycparser-2.21 pyparsing-3.1.1 resolvelib-0.5.4
```
2. using yum
```bash
$> yum install ansible
```
## Ansilbe-cmdb

A fact gathering tools, [see also](https://ansible-cmdb.readthedocs.io/en/latest/)

```bash
$> sudo pip3 install ansible-cmdb
$> sudo ln -s /usr/bin/python3 /usr/bin/python
```

## Create Workspace with [best-practices](https://docs.ansible.com/ansible/2.8/user_guide/playbooks_best_practices.html)

```bash
$> tree playbooks -L 4
playbooks
├── ansible.cfg
├── #put playbook.yaml files here
├── collections
├── filter_plugins
├── inventories
│   ├── production
│   │   ├── group_vars
│   │   └── host_vars
│   └── staging
│       ├── group_vars
│       └── host_vars
├── library
├── module_utils
├── roles
└── scripts #put custom script here

```

## Setup for Manage Linux Nodes

```
$> ssh-keygen -t rsa
$> ssh-copy-id -i ~/.ssh/id_rsa.pub vagrant@192.168.56.11
```

## Setup for Manage Windows Nodes
```
pip install pywinrm
```