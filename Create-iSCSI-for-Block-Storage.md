This is after the completion of the Ceph Block Storage

This portion is a standard iscsi installation, just to combine the process with the previous created ceph block partition. Keep in mind that ceph partition in the ceph client should NOT be mounted for local use, otherwise the iscis installation will fail. 

In our case, the iSCSI target is at the SAME machine as the ceph client. iSCSI client is another machine. It can be a host machine or VM. In the case, it is a host machine.

reference to https://kifarunix.com/how-to-install-and-configure-iscsi-storage-server-on-ubuntu-18-04/

iSCSI target is therefore, a server that offers access to the shared storage devices while iSCSI initiator functions like a client that connects to the target and access the shared storage.

#Configure iSCSI target
Install the targetcli, administration tool for viewing and managing the target configurations.
apt -y install targetcli-fb

On the targetcli administration tool is installed, proceed to configure the iSCSI target.

#Create the backend storage device (backstore)
To configure the backend storage launch the admin tool, targetcli. When run, it launches an interactive prompt.

targetcli 
Warning: Could not load preferences file /root/.targetcli/prefs.bin.
targetcli shell version 2.1.fb43
Copyright 2011-2013 by Datera, Inc and others.
For help on commands, type 'help'.
/>

To create a backstore, you can cd to backstores/block or backstores/fileio and create the respective backstore.  To create a block backstore, run the command below make the appropriate substitutions.
/> backstores/block create name=iscsi-disk01 dev=/dev/sdb
Created block storage object iscsi-disk01 using /dev/sdb.
/>

Run the ls command to see an overview of what we have created.
/> ls
o- / ............................................................................................... [...]
  o- backstores .................................................................................... [...]
  | o- block ........................................................................ [Storage Objects: 1]
  | | o- iscsi-disk01 ......................................... [/dev/sdb (2.0GiB) write-thru deactivated]
  | o- fileio ....................................................................... [Storage Objects: 1]
  | | o- iscsi_file ........................                                           []
  | o- pscsi ........................................................................ [Storage Objects: 0]
  | o- ramdisk ...................................................................... [Storage Objects: 0]
  o- iscsi .................................................................................. [Targets: 0]
  o- loopback ............................................................................... [Targets: 0]
  o- vhost .................................................................................. [Targets: 0]
/>

# Create the iSCSI Target and Portal
To create an iSCSI target, navigate to scsi directory run the create command specifying the IQN of the target followed by the name of the target itself as shown below.
NOTE the naming rule :
[ iqn.(year)-(month).(reverse of domain name):(name of your choice) ]
However, if are you lazy to type all these, just run the create command and it will automatically assign an IQN as well as the target  name.
/> iscsi/ 
/iscsi> create iqn.2018-08.com.example.storagesrv01.target01
Created target iqn.2018-08.com.example.storagesrv01.target01.
Created TPG 1.
Global pref auto_add_default_portal=true
Created default portal listening on all IPs (0.0.0.0), port 3260.
/iscsi>

As you can see on the last line, a default portal listening on TCP port 3260 is created when the target is created. To verify this, run ls command.

/iscsi> ls
o- iscsi .................................................................................... [Targets: 1]
  o- iqn.2018-08.com.example.storagesrv01.target01 ............................................. [TPGs: 1]
    o- tpg1 ....................................................................... [no-gen-acls, no-auth]
      o- acls .................................................................................. [ACLs: 0]
      o- luns .................................................................................. [LUNs: 0]
      o- portals ............................................................................ [Portals: 1]
        o- 0.0.0.0:3260 ............................................................................. [OK]
/iscsi>

#Set up the LUN
LUN is needed to associate a block device with a specific TPG. To create the LUN, naviate to the target portal group (tpg1) created above and create a LUN for both the block and fileio backstores created above.

/iscsi> iqn.2018-08.com.example.storagesrv01.target01/tpg1/
/iscsi/iqn.20...target01/tpg1> luns/ create /backstores/block/iscsi-disk01 
Created LUN 0.
/iscsi/iqn.20...target01/tpg1> luns/ create /backstores/fileio/iscsi_file 
Created LUN 1.
/iscsi/iqn.20...target01/tpg1>

# Set up Access Control Lists (ACL)
ACL is used to specify the clients (iSCSI intiators) allowed to access the iSCSI target backstores. To cteate an ACL for an intiator, run create command with IQN of the initiator just like as did above.

/iscsi/iqn.20...target01/tpg1> acls/ 
/iscsi/iqn.20...t01/tpg1/acls> create iqn.2018-08.com.example.srv01.initiator01
Created Node ACL for iqn.2018-08.com.example.srv01.initiator01
Created mapped LUN 1.
Created mapped LUN 0.
/iscsi/iqn.20...t01/tpg1/acls>
com.example.srv01 is a eversed domain name for out iSCSI client. The step might be fail if the acl name string has wrong name strings.

#Set User ID and password for iSCSI initiator authentication
Set the userid and password as shown  below and exit the targetcli admin console. When you exit the console, all the changes are saved automatically.
/iscsi/iqn.20...t01/tpg1/acls> iqn.2018-08.com.example.srv01.initiator01/
/iscsi/iqn.20...1.initiator01> set auth userid=username
Parameter userid is now 'username'.
/iscsi/iqn.20...1.initiator01> set auth password=strongpassword
Parameter password is now 'strongpassword'.
/iscsi/iqn.20...1.initiator01> exit
Global pref auto_save_on_exit=true
Last 10 configs saved in /etc/rtslib-fb-target/backup.
Configuration saved to /etc/rtslib-fb-target/saveconfig.json

Once the changes are saved, start the target service and it should now be listening on port 3206. If firewall is running, allow iscsi target through it.

Now that all is well, let proceed to configure the iSCSI initiator.

#Configure iSCSI Initiator
Install iSCSI initiator packages
apt -y install open-iscsi

Edit the /etc/iscsi/initiatorname.iscsi and set the IQN of the initiator to be just the same as the one we created on the target above you can comment out the existing and add a new one as shown below.
iqn.2018-08.com.example.srv01.initiator01

# vim /etc/iscsi/initiatorname.iscsi

#InitiatorName=iqn.1993-08.org.debian:01:02068a9161c
InitiatorName=iqn.2018-08.com.example.srv01.initiator01

Edit the /etc/iscsi/iscsid.conf configuration file to set the authentication method and specify the username and password defined above, under the CHAP settings

vim /etc/iscsi/iscsid.conf
51 # CHAP Settings
52 # *************
53 
54 # To enable CHAP authentication set node.session.auth.authmethod
55 # to CHAP. The default is None.
56 node.session.auth.authmethod = CHAP   <-------- uncomment this line
57 
58 # To set a CHAP username and password for initiator
59 # authentication by the target(s), uncomment the following lines:
60 node.session.auth.username = username   <---- uncomment and set the right user
61 node.session.auth.password = password     < - uncomment and set the right password

Save the configuration file and restart and enable both iscsid and iscsi services.

Save the configuration file and restart and enable both iscsid and iscsi services.
(run in root)
systemctl restart iscsid open-iscsi
systemctl enable iscsid open-iscsi

Next, run target discovery against our iSCSI target server to find out the shared targets.
iscsiadm -m discovery -t sendtargets -p 192.168.43.154
192.168.43.154:3260,1 iqn.2018-08.com.example.storagesrv01.target01

From the output above, we can see that the avaiable target is iqn.2018-08.com.example.storagesrv01.target01 and in order to use it, we need to login to it. Run the command below to login to the target.

iscsiadm -m node --login 
Logging in to [iface: default, target: iqn.2018-08.com.example.storagesrv01.target01, portal: 192.168.43.154,3260] (multiple)
Login to [iface: default, target: iqn.2018-08.com.example.storagesrv01.target01, portal: 192.168.43.154,3260] successful.

You can also login to target by specifying the iqn as in:
iscsiadm -m node -T iqn.2018-08.com.example.storagesrv01.target01 -l

Once logged in, you can run the following command to see the details of the established session.

iscsiadm -m session -o show 
tcp: [1] 192.168.43.154:3260,1 iqn.2018-08.com.example.storagesrv01.target01 (non-flash)

To increase the verbosity of the session details, pass option -P with the levels of verbosity, 0-3 with 0 meaning less verbose and 3 most verbose
iscsiadm -m session -o show -P 1

To check fileio and block disks shared from the iSCSI target, run the following command.

lsblk --scsi
NAME HCTL    TYPE VENDOR  MODEL         REV TRAN
sda  2:0:0:0 disk ATA     VBOX HARDDISK 1.0 sata
**sdb  3:0:0:0 disk LIO-ORG iscsi-disk01  4.0 iscsi**
sr0  0:0:0:0 rom  VBOX    CD-ROM        1.0 ata
sr1  1:0:0:0 rom  VBOX    CD-ROM        1.0 ata

To make these devices usable, we need to partition them, create filesystems on them and mount them.
To partition the devices, you can use any partitioning system you are comfortable with. In our case we used parted in a scripted format as shown below.
parted -s /dev/sdb "mklabel msdos"
parted -s /dev/sdb "mkpart primary 0% 100%" 
mkfs.ext4 /dev/sdb1

Create the mount points to mount the filesystems created above
mkdir /media/{iscsi_disk01,iscsi_disk02}
mount /dev/sdb1 /media/iscsi_disk01

Confirm the mounting
df -h
Filesystem                  Size Used Avail Use% Mounted on
...
/dev/sdb1                   2.0G 6.0M 1.9G    1% /media/iscsi_disk01
Finally, that is all it takes to configure iSCSI storage server and access this storage from a client.

To automount these storages on system reboot, you can add their entries in the fstab.




