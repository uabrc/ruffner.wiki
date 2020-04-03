# Useful Links
* [Enable live migration in Bright OpenStack](https://community.brightcomputing.com/question/5d6614ba08e8e81e885f1aa1)
* [How to live migrate CoD clusters in Bright OpenStack](https://community.brightcomputing.com/question/5d6614ba08e8e81e885f1aa3)
* [What the difference between nova migrate and nova evacuate](https://serverfault.com/questions/759787/openstack-what-the-difference-between-nova-migrate-and-nova-evacuate)

# Enable Live Migration
Configure `libvirtd` in the software image to allow `tcp listening` by editing `/cm/images/<image>/etc/libvirt/libvirtd.conf`

```shell
listen_tls = 0 listen_tcp = tcp_port = "16509"
```

Modify `/cm/images/<image>/etc/sysconfig/libvirtd` to add the `--listen` argument
```shell
LIBVIRTD_ARGS="--listen"
```

Next, configure the Nova `live_migration_uri` via Bright CMSH
```shell
$ cmsh

% configurationoverlay
% use openstackcontrollers
% customizations
% add /etc/nova/nova.conf
% entries
% add DEFAULT live_migration_uri "qemu+ssh://%s/system"
% commit

% home
% device imageupdate -n n4,n5,n6

% device foreach -n n4,n5,n6 ( services; restart libvirtd; restart openstack-nova-compute )
```

Verify that `libvirtd` is listening on `16509/tcp`
```shell
sudo pdsh -w n4,n5,n6 'netstat -apnt | grep libvirtd'
```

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

# Disable Nova Compute Node for Maintenance
The following command will disable the `nova-compute` service on the specified node/host.

First, identify the Nova compute nodes
```shell
openstack compute service list | grep nova-compute

| 17 | nova-compute     | n4  | default  | enabled | up    | 2020-04-03T20:15:58.000000 |
| 18 | nova-compute     | n5  | default  | enabled | up    | 2020-04-03T20:15:51.000000 |

```

```shell
openstack compute service set --disable --disable-reason "Patching and reboot" n4 nova-compute
```