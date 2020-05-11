This the is the step after the ceph cluster.

 Ceph Object Gateway is an object storage interface built on top of librgw to provide applications with a RESTful gateway to Ceph clusters. It supports two interfaces:

    S3-compatible: Provides object storage functionality with an interface that is compatible with a large subset of the Amazon S3 RESTful API.

    Swift-compatible: Provides object storage functionality with an interface that is compatible with a large subset of the OpenStack Swift API. 

The Object Gateway daemon uses an embedded HTTP server (CivetWeb) for interacting with the Ceph cluster. Since it provides interfaces compatible with OpenStack Swift and Amazon S3, the Object Gateway has its own user management. Object Gateway can store data in the same cluster that is used to store data from CephFS clients or RADOS Block Device clients. The S3 and Swift APIs share a common name space, so you may write data with one API and retrieve it with the other. 

# create new rgw server

apt install openssh-server
systemctl enable --now sshd

apt install python-minimal

On all the ceph nodes, create the ceph user with passwordless sudo required for installing ceph packages and configurations as shown below. Do not use the username ceph as it is reserved.
Replace cephadmin username accordingly.

useradd -m -s /bin/bash cephadmin
passwd cephadmin
echo "cephadmin ALL=(ALL:ALL) NOPASSWD:ALL" >> /etc/sudoers.d/cephadmin
chmod 0440 /etc/sudoers.d/cephadmin

On ceph-admin node, switch to cephadmin user created above;
su - cephadmin
ssh-copy-id cephadmin@....
Enter password at each prompt to copy generated SSH keys for password-less authentication from Ceph admin to the Ceph nodes.

#Deploy Ceph RGW
(on Admin server)
Install Ceph packages on the Ceph client by running the command below. Run Ceph deployment from the ceph user configuration directory.
su - cephadmin
cd cluster/
ceph-deploy install rgwceph-VirtualBox
(must be in the cluster director, or it will fail)

Copy Ceph configuration and keys to Ceph client.
ceph-deploy admin ceph-client


# Create a Gateway Instance
From the working directory of your administration server, create an instance of the Ceph Object Gateway on the Ceph Object Gateway. For example:
ceph-deploy rgw create <gateway-node1>

Once the gateway is running, you should be able to access it on port 7480 with an unauthenticated request like this:
http://client-node:7480

If the gateway instance is working properly, you should receive a response like this:

<?xml version="1.0" encoding="UTF-8"?>
<ListAllMyBucketsResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
       <Owner>
               <ID>anonymous</ID>
               <DisplayName></DisplayName>
       </Owner>
       <Buckets>
       </Buckets>
</ListAllMyBucketsResult>

If at any point you run into trouble and you want to start over, execute the following to purge the configuration:

ceph-deploy purge <gateway-node1> [<gateway-node2>]
ceph-deploy purgedata <gateway-node1> [<gateway-node2>]


