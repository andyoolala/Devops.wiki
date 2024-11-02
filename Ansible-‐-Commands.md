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

## initial 
```
$> cd $ANSIBLE_HOME
$> vi ansible.cfg
[defaults]
collections_paths = /path/to/custom/collections
```

## install collection using tar file
```
$> ansible-galaxy collection install something.gz

https://galaxy.ansible.com/ui/repo/published/ibm/power_aix/
```
