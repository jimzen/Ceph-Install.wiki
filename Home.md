Welcome to the Ceph-Install wiki!

Setup Three Node Ceph Storage Cluster on Ubuntu 18.04

Ceph Storage Cluster setup requires at least one Ceph Monitor, Ceph Manager, and Ceph OSD (Object Storage Daemon) and may be Ceph Metadata Server for providing Ceph File System Storage.
Architecture of our deployment
Setup Three Node Ceph Storage Cluster on Ubuntu 18.04

Different Ceph components are used in the above;

    Ceph Object Storage Daemon (OSD, ceph-osd)
        It provides ceph object data store.
        It also performs data replication , data recovery, rebalancing and provides storage information to Ceph Monitor.
    Ceph Monitor (ceph-mon)
        It maintains maps of the entire ceph cluster state including monitor map, manager map, the OSD map, and the CRUSH map.
        manages authentication between daemons and clients
    Ceph Deploy/Admin node (ceph-deploy)
        It is the node on which Ceph deployment script (ceph-deploy) is installed on.
    Ceph Manager (ceph-mgr)
        keeps track of runtime metrics and the current state of the Ceph cluster, including storage utilization, current performance metrics, and system load.
        manages and exposes Ceph cluster web dashboard and API.
        At least two managers are required for HA.


Prepare Ceph Nodes for Ceph Storage Cluster Deployment on Ubuntu 18.04
Attach Storage Disks to Ceph OSD Nodes

Each Ceph OSD node in our architecture above has unallocated LVM logical volumes of 4 GB each.
(How to do that before the VM starts??)

===========================
Install SSH Server
Ceph deployment through ceph-deploy utility requires that an SSH server is installed on all the nodes.
Ubuntu 18.04 comes with SSH server already installed. If not, install and start it as follows;

apt install openssh-server
service sshd start

Install Python 2

Python 2 is required to deploy Ceph on Ubuntu 18.04. You can install Python 2 by executing the command below on all the Ceph nodes;

apt install python-minimal


Create Ceph Deployment User

On all the ceph nodes, create the ceph user with passwordless sudo required for installing ceph packages and configurations as shown below. Do not use the username ceph as it is reserved.

Replace cephadmin username accordingly.

useradd -m -s /bin/bash cephadmin
passwd cephadmin
echo "cephadmin ALL=(ALL:ALL) NOPASSWD:ALL" >> /etc/sudoers.d/cephadmin
chmod 0440 /etc/sudoers.d/cephadmin


