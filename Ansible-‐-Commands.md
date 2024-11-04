## `ansible` : ansible Ad-hoc  

### get facts

```
$> ansible all -m gather_facts
```

## `ansible-doc` : get ansible module's document
```
$> ansible-doc  user
```


## `ansible-galaxy`  

### configure default collections path
```
$> cd $ANSIBLE_HOME
$> vi ansible.cfg
[defaults]
collections_paths = $ANSIBLE_HOME/collections
```

### install collection using tar file
```
$> ansible-galaxy collection install something.gz

```

## `ansible-vault`

### create a secrets.yml file
```
$> cd $ANSIBLE_HOME
$> vi secrets.yml
-- put your secret variables here
become_password : "XXXXXXXXXX"
ssh_password : "XXXXXXXXXXX"
```
### encrypt the file using ansible-vault

```
$> ansible-vault encrypt secrets.yml
New Vault password:
```

### define vars_file in playbooks
```
  vars_files:
      - secrets.yml
```

### execute playbook through vault-pass

```
$> ansible-playbook playbook.yml --ask-vault-pass 
-- or
$> ansible-playbook playbook.yml --vault-password-file ~/password.txt

```