## Create Workspace with [best-practices](https://docs.ansible.com/ansible/2.8/user_guide/playbooks_best_practices.html)

```bash
$> tree playbooks -L 4
playbooks
├── ansible.cfg
├── #put playbook.yaml files here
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