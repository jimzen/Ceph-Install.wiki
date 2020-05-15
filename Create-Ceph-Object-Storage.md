This the is the step after the ceph cluster.(OSD1, OSD2, OSD3 and ADMIN nodes are running and up)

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

     ceph-deploy rgw create rgwceph-VirtualBox

Once the gateway is running, on the rgw gateway, you should be able to access it on port 7480 with an unauthenticated request like this:
http://localhost:7480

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




#Using the Gateway
To use the REST interfaces, first create an initial Ceph Object Gateway user for the S3 interface. Then, create a subuser for the Swift interface. You then need to verify if the created users are able to access the gateway.

Create a RADOSGW User for S3 Access

A radosgw user needs to be created and granted access. The command man radosgw-admin will provide information on additional command options.

To create the user, execute the following on the gateway host

     sudo radosgw-admin user create --uid="testuser" --display-name="First User"

Note
The values of keys->access_key and keys->secret_key are needed for access validation. 

Access Verification
Test S3 Access

You need to write and run a Python test script for verifying S3 access. The S3 access test script will connect to the radosgw, create a new bucket and list all buckets. The values for aws_access_key_id and aws_secret_access_key are taken from the values of access_key and secret_key returned by the radosgw-admin command.

Execute the following steps:

    You will need to install the python-boto package:
    sudo yum install python-boto

    Create the Python script:
    vi s3test.py

Add the following contents to the file:
    import boto.s3.connection

    access_key = 'I0PJDPCIYZ665MW88W9R'
    secret_key = 'dxaXZ8U90SXydYzyS5ivamEP20hkLSUViiaR+ZDA'
    conn = boto.connect_s3(
        aws_access_key_id=access_key,
        aws_secret_access_key=secret_key,
        host='{hostname}', port={port},
        is_secure=False, calling_format=boto.s3.connection.OrdinaryCallingFormat(),
       )

    bucket = conn.create_bucket('my-new-bucket')
    for bucket in conn.get_all_buckets():
       print "{name} {created}".format(
        name=bucket.name,
        created=bucket.creation_date,
    )

Replace {hostname} with the hostname of the host where you have configured the gateway service i.e., the gateway host. Replace {port} with the port number you are using with Civetweb.

Run the script:
python s3test.py

The output will be something like the following:
my-new-bucket 2015-02-16T17:09:10.000Z

https://docs.ceph.com/docs/mimic/install/install-ceph-gateway/