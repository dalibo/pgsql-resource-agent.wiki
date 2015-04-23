# Description

This quick install assume:
* the operating system is an up-to-date CentOS 6
* the servers composing the cluster nodes are named srv1, srv2, ...
* IP addresses are 192.168.1.101, 102, ...

In this document, a "node" define a server with one (or more) IP address and "cluster" define a group of node. 

# System setup

The commands in this chapter must be executed on all node of your cluster.

## PosgreSQL installation

We advice to install the PGDG repository to install recent version of PostgreSQL. This resource agent requires PostgreSQL 9.3 and above. Pick the url and install the package suiting your PostgreSQL and operation system versions there: <http://yum.postgresql.org/repopackages.php>
```bash
yum install http://yum.postgresql.org/9.4/redhat/rhel-6-x86_64/pgdg-centos94-9.4-1.noarch.rpm
```

Then, install PostgreSQL and its dependencies:
```bash
yum install postgresql94 postgresql94-contrib postgresql94-server
```

## Pacemaker and resource agent installation

Under centos 6, the cluster stack rely on `CMAN` and the `pcs` command line client interface. Everything is available straight from the centos repository:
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
We need to make sure each node name composing the cluster resolves to its IP address. Edit your `/etc/hosts.conf` file:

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

