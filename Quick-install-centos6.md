# PosgreSQL installation

We advice to install the PGDG repository to install recent version of PostgreSQL. This resource agent requires PostgreSQL 9.3 and above. Pick the url and install the package suiting your PostgreSQL and operation system versions there: <http://yum.postgresql.org/repopackages.php>
```bash
yum install http://yum.postgresql.org/9.4/redhat/rhel-6-x86_64/pgdg-centos94-9.4-1.noarch.rpm
```

Then, install PostgreSQL and its dependencies:
```bash
yum install postgresql94 postgresql94-contrib postgresql94-server
```

# Pacemaker installation

Under centos 6, the cluster stack rely on `CMAN` and the `pcs` command line client interface. Everything is available straight from the centos repository:
```bash
yum install cman corosync pacemaker pcs resource-agents
```