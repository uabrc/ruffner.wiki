# Useful Links
* [Enable live migration in Bright OpenStack](https://community.brightcomputing.com/question/5d6614ba08e8e81e885f1aa1)
* [How to live migrate CoD clusters in Bright OpenStack](https://community.brightcomputing.com/question/5d6614ba08e8e81e885f1aa3)
* [What the difference between nova migrate and nova evacuate](https://serverfault.com/questions/759787/openstack-what-the-difference-between-nova-migrate-and-nova-evacuate)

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