# Useful Links
* Bright Computing Live Migration: https://community.brightcomputing.com/question/5d6614ba08e8e81e885f1aa3

# Identify Running VMs
Running VMs can be listed for all users by an administrator via the `openstack server list --all-projects` command.

* List all running (ACTIVE) VMs across the cluster:
```shell
openstack server list --all-projects --status active
```

* List all active VMs displaying only the ID and Name and removing the pretty table output
```shell
openstack server list --all-projects --status active -f value -c ID -c Name
```

* List all active VMs on a single compute node
```shell
openstack server list --all-projects --status active -f value -c ID --host n1
```