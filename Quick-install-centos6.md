# Description

This quick install assume:
* the operating system is an up-to-date CentOS 6
* the servers composing the cluster nodes are named srv1, srv2, ...
* IP addresses are 192.168.1.101, 102, ...
* IP address of the master is 192.168.1.110
* you are fluent in PostgreSQL mechanisms and setup.

In this document, a "node" defines a server with one (or more) IP address and "cluster" defines a group of nodes.

# System setup

The commands in this chapter must be executed on all nodes of your cluster.

## PosgreSQL installation

We advise to install the PGDG repository to install recent version of PostgreSQL. This resource agent requires PostgreSQL 9.3 and above. Pick the url and install the package suiting your PostgreSQL and operating system versions there: <http://yum.postgresql.org/repopackages.php>
```bash
yum install http://yum.postgresql.org/9.4/redhat/rhel-6-x86_64/pgdg-centos94-9.4-1.noarch.rpm
```

Then, install PostgreSQL and its dependencies:
```bash
yum install postgresql94 postgresql94-contrib postgresql94-server
```

## Pacemaker and resource agent installation

Under CentOS 6, the cluster stack rely on `CMAN` and the `pcs` command line client interface. Everything is available straight from the CentOS repository:
```bash
yum install cman corosync pacemaker pcs resource-agents
```
To install the Resource Agent, we clone this repository and create a dedicated provider called "pgsql":

```bash 
cd /usr/local/src
git clone https://github.com/dalibo/pgsql-resource-agent.git
cd pgsql-resource-agent
git checkout -t -b multistate origin/multistate
mkdir -p /usr/lib/ocf/resource.d/pgsql
ln -s /usr/local/src/pgsql-resource-agent/pgsqlms /usr/lib/ocf/resource.d/pgsql/
```


## Networking

It is advised to disable Network Manager when setting up a Pacemaker cluster:
```bash
chkconfig NetworkManager off
service NetworkManager stop
```

## Hostname resolution
We need to make sure each node name composing the cluster resolves to its IP address. Edit your `/etc/hosts` file:

```
192.168.1.101 srv1
192.168.1.102 srv2
192.168.1.103 srv3
192.168.1.104 srv4
```

## Firewalling

We need to open the ports required by corosync, PostgreSQL and pcsd.
```bash
service iptables start

# corosync
iptables -I INPUT -p udp -m state --state NEW -m multiport --dports 5404,5405 -j ACCEPT

# pcsd
iptables -I INPUT -p tcp --dport 2224 -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -I OUTPUT -p tcp --sport 2224 -m state --state ESTABLISHED -j ACCEPT

# postgres
iptables -I INPUT -p tcp --dport 5432 -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -I OUTPUT -p tcp --sport 5432 -m state --state ESTABLISHED -j ACCEPT

service iptables save
```

# PostgreSQL setup

This resource agent requires that all PostgreSQL instances have already been set up, including the streaming replication.

We create a first PostgreSQL instance on the srv1 node, then we will clone it to the other ones. Note that we do not pay much attention to a strict authentication here. 

On "srv1" as root:
```bash
service postgresql-9.4 initdb

cat <<EOF >> ~postgres/9.4/data/postgresql.conf 
listen_addresses = '*'
wal_level = hot_standby
max_wal_senders = 10
hot_standby = on
hot_standby_feedback = on
EOF

cat <<EOF >> ~postgres/9.4/data/pg_hba.conf
host replication postgres 0.0.0.0/0 trust
EOF
```

The resource agent require a template "recovery.conf" that will be simply copied to start an instance as standby. You need to setup at least parameters `standby_mode`, `primary_conninfo` and force `recovery_target_timeline` to 'latest':
```bash
cat <<EOF > ~postgres/9.4/data/recovery.conf.pcmk
standby_mode = on
primary_conninfo = 'host=192.168.1.110'
recovery_target_timeline = 'latest'
EOF
chown postgres: ~postgres/9.4/data/recovery.conf.pcmk
```

You can now start your freshly created and set up PostgreSQL instance on "srv1":
```bash
service postgresql-9.4 start
```

On all the other nodes, we clone this first instance in the same `PGDATA`. As "postgres" user, run:
```bash
pg_basebackup -h srv1 -D ~postgres/9.4/data/ -X stream -P
```

Finally, as only Pacemaker should have control over these PostgreSQL instances, we stop and disable them as a service on *all* the nodes:
```bash
# on all nodes
service postgresql-9.4 stop
chkconfig postgresql-9.4 off
```

# Cluster setup
## pcsd

The `pcsd` deamon allows to setup the cluster from one node and propagate it on all the other nodes. The following commands shows how to set it up.

First, we need to set a password to the user hacluster. To keep it simple, set the same password on all the nodes:
```bash
# on all nodes
passwd hacluster
```

We can now enable the pcsd service and start it everywhere
```bash
# on all nodes
chkconfig pcsd on
service pcsd start
```

We should now authenticate all node to each others so we can edit and propagate the cluster setup from every node of the cluster:
```
# on all nodes
pcs cluster auth -u hacluster srv1 srv2 srv3 srv4
```

## Cluster creation using pcs

The following commands should be executed from one of the cluster nodes only. The results are propagated by pcsd. Here is how to create our cluster:
```bash
pcs cluster setup --name cluster_pgsql srv1 srv2 srv3 srv4
```

Optionally, you can set the cluster in debug mode to log much more information. Unfortunately, this takes place in the CMAN specific "/etc/cluster/cluster.conf" XML file and require the old `ccs` command to edit it. After each modification to this file, we need to sync it to all the other node using `pcs`.

Here is how to enable the debug mode, so you can have have much more information from log files:
```bash
ccs -f /etc/cluster/cluster.conf --setlogging debug=on
pcs cluster sync
```

A good practice in cluster environments is to have multiple network accesses through multiple interfaces and IP addresses. The `pcs` command line is supposed to be able to add alternative network interfaces for each node, but it appears it currently does not support the CMAN stack. So we must set them using `ccs` again. Here is an example to add the interface called "srv1b" to node "srv1":
```bash
ccs -f /etc/cluster/cluster.conf --addalt srv1 srv1b
pcs cluster sync
```

Repeat this command for all your alternate IP addresses on all your nodes. Do not forget to set the alternate interfaces in the "/etc/hosts" files of your nodes.

Now, we can start the cluster:
```bash
pcs cluster start --all
```

This command start the cluster on all the nodes. After completing, here are some useful command to check the cluster health and status of your cluster:
```
[root@srv1 ~]# pcs cluster status
Cluster Status:
 Last updated: Thu Apr 23 16:23:15 2015
 Last change: Thu Apr 23 16:12:29 2015
 Stack: cman
 Current DC: srv1 - partition with quorum
 Version: 1.1.11-97629de
 4 Nodes configured
 0 Resources configured

PCSD Status:
  srv1: Online
  srv2: Online
  srv3: Online
  srv4: Online

[root@srv1 ~]# corosync-cfgtool -s 
Printing ring status.
Local node ID 1
RING ID 0
        id      = 192.168.1.101
        status  = ring 0 active with no faults

[root@srv1 ~]# /usr/sbin/corosync-objctl  runtime.totem.pg.mrp.srp.members
runtime.totem.pg.mrp.srp.1.ip=r(0) ip(192.168.1.101) 
runtime.totem.pg.mrp.srp.1.join_count=1
runtime.totem.pg.mrp.srp.1.status=joined
runtime.totem.pg.mrp.srp.2.ip=r(0) ip(192.168.1.102) 
runtime.totem.pg.mrp.srp.2.join_count=1
runtime.totem.pg.mrp.srp.2.status=joined
runtime.totem.pg.mrp.srp.3.ip=r(0) ip(192.168.1.103) 
runtime.totem.pg.mrp.srp.3.join_count=1
runtime.totem.pg.mrp.srp.3.status=joined
runtime.totem.pg.mrp.srp.4.ip=r(0) ip(192.168.1.104) 
runtime.totem.pg.mrp.srp.4.join_count=1
runtime.totem.pg.mrp.srp.4.status=joined
```

## Stonith setup

Stonith is the deamon in charge of the node fencing in a Pacemaker stack. When a node is in an unknown state, we should make sure it will not be able to come back in the cluster before any other actions (usually a failover) to avoid any split brain situation. 

For this documentation, we are using a common I/O fencing method using a manageable network switch through SNMP (a simple and cheap DLINK DGS-1210-24). In this architecture, the stonith deamon responsible to fence a node will shutdown the network port(s) of the node using SNMP.

The package "fence-agents" (installed as a dependency of cman) provides many fencing agents, including the one that suits our architecture: "fence_ifmib". The following commands demonstrates how to use it to manually shutdown a network port, and then bring it up again:

```
fence_ifmib --ip 192.168.1.4 --community private --plug 15 --action off
Success: Powered OFF
fence_ifmib --ip 192.168.1.4 --community private --plug 15 --action on
Success: Powered ON
```

The arguments are:
* `--ip`: IP address of the switch ;
* `--community`: the SNMP community string ;
* `--plug`: the network port the action will be applied against ;
* `--action`: the requested action ("off" to shut down the port for example).

From this point, it is a good practice to apply the configuration changes to a file and not directly against the cluster, to avoid unnecessary resources movements and unexpected node fencing.
To create this file:
```bash
pcs cluster cib cluster_pgsql.xml
```

Then we can set up the cluster so it uses that fencing agent, `192.168.1.4` being the IP address of the switch, and ports `11` to `14` the network ports used respectively by the nodes `srv1` to `srv4`:

```bash
pcs -f cluster_pgsql.xml stonith create fence_ifmib_srv1 fence_ifmib pcmk_host_check="static-list" pcmk_host_list="srv1" ipaddr="192.168.1.4" port="11" community="private" action="off"
pcs -f cluster_pgsql.xml stonith create fence_ifmib_srv2 fence_ifmib pcmk_host_check="static-list" pcmk_host_list="srv2" ipaddr="192.168.1.4" port="12" community="private" action="off"
pcs -f cluster_pgsql.xml stonith create fence_ifmib_srv3 fence_ifmib pcmk_host_check="static-list" pcmk_host_list="srv3" ipaddr="192.168.1.4" port="13" community="private" action="off"
pcs -f cluster_pgsql.xml stonith create fence_ifmib_srv4 fence_ifmib pcmk_host_check="static-list" pcmk_host_list="srv4" ipaddr="192.168.1.4" port="14" community="private" action="off"
```

We also need to define location constraint to forbid a fencing resource to run on the node it is supposed to fence:
```bash
pcs -f cluster_pgsql.xml constraint location fence_ifmib_srv1 avoids srv1=INFINITY
pcs -f cluster_pgsql.xml constraint location fence_ifmib_srv2 avoids srv2=INFINITY
pcs -f cluster_pgsql.xml constraint location fence_ifmib_srv3 avoids srv3=INFINITY
pcs -f cluster_pgsql.xml constraint location fence_ifmib_srv4 avoids srv4=INFINITY
```
To apply the changes from the file to the running cluster:
```bash
pcs cluster cib-push ccluster_pgsql.xml
```

