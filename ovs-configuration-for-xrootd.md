some preliminary notes on subj.


### configuration for VM with two network interfaces:

the main reason for adding second network is security: I don't want to give to everyone access to openstack internal network.
If someone need access to xrootd service (and hence to openstack internal network) he must configure this explicitly. Any way we need to discuss this after we got working prototype.


at present time we have two networks:

1. standard network 10.0.0.0/24 with floating IP configured 

2. network 10.30.30.0/24 for access to xrootd/ceph on nodes



configuration issue is the following: default GW must point to NET1 GW, but due to the fact that both networks are configured using DHCP, and NET2 configured after NET1 default GW is set to NET2 GW. I don't want to set GW explicitly because I'd like to make VM template as general as possible.

Current solution: to set which network card must be configured as default GW one should add to ifcfg-eth0(net1) 

`DEFROUTE=yes`

and to ifcfg-eth1(net2) (may be it's not required)

`DEFROUTE=no`

### how to configure OVS to allow VM to access node on which it runs

The main problem is to find tag associated with NET2 

`ovs-vsctl show`

current method: brutforce

After you know proper tag you can add a port to OVS br-int bridge and set an IP on it
`ovs-vsctl add-port br-int ceph tag=2 -- set interface ceph type=internal

ifconfig ceph 10.30.30.217 netmask 255.255.255.0 up

ping 10.30.30.10
`

if you want to reset configuration you need to delete port:

`ovs-vsctl del-port br-int ceph`


`ovsdb-tool show-log -m`

output:

<pre>
record 259: 2015-02-11 23:02:31.077 "ovs-vsctl: /usr/bin/ovs-vsctl --timeout=120 -- --if-exists del-port qvo626befdf-35 -- add-port br-int qvo626befdf-35 -- set Interface qvo626befdf-35 external-ids:iface-id=626befdf-350d-4bdd-a098-82e541c8ec2e external-ids:iface-status=active external-ids:attached-mac=fa:16:3e:55:c6:a1 external-ids:vm-uuid=83d77f51-893c-401b-9ea6-bf6b222c3561"
	table Port insert row "qvo626befdf-35" (5f0e8f34):
	table Interface insert row "qvo626befdf-35" (385fdd84):
	table Bridge row "br-int" (c6b4698f):
	table Open_vSwitch row a47d55d3 (a47d55d3):

record 260: 2015-02-11 23:02:31.083
	table Interface row "qvo626befdf-35" (385fdd84):
	table Open_vSwitch row a47d55d3 (a47d55d3):

record 261: 2015-02-11 23:02:32.505 "ovs-vsctl: /usr/bin/ovs-vsctl --timeout=120 -- --if-exists del-port qvof1c22fe5-97 -- add-port br-int qvof1c22fe5-97 -- set Interface qvof1c22fe5-97 external-ids:iface-id=f1c22fe5-977a-491e-89ab-f7fbc785799b external-ids:iface-status=active external-ids:attached-mac=fa:16:3e:b4:8c:db external-ids:vm-uuid=83d77f51-893c-401b-9ea6-bf6b222c3561"
	table Port insert row "qvof1c22fe5-97" (bcea91b7):
	table Interface insert row "qvof1c22fe5-97" (4f678c32):
	table Bridge row "br-int" (c6b4698f):
	table Open_vSwitch row a47d55d3 (a47d55d3):

record 262: 2015-02-11 23:02:32.510
	table Interface row "qvof1c22fe5-97" (4f678c32):
	table Open_vSwitch row a47d55d3 (a47d55d3):

record 263: 2015-02-11 23:02:33.350 "ovs-vsctl: /usr/bin/ovs-vsctl --timeout=10 set Port qvo626befdf-35 tag=1"
	table Port row "qvo626befdf-35" (5f0e8f34):
	table Open_vSwitch row a47d55d3 (a47d55d3):

record 264: 2015-02-11 23:02:33.351
	table Open_vSwitch row a47d55d3 (a47d55d3):

record 265: 2015-02-11 23:02:34.973 "ovs-vsctl: /usr/bin/ovs-vsctl --timeout=10 set Port qvof1c22fe5-97 tag=2"
	table Port row "qvof1c22fe5-97" (bcea91b7):
	table Open_vSwitch row a47d55d3 (a47d55d3):

record 266: 2015-02-11 23:02:34.974
	table Open_vSwitch row a47d55d3 (a47d55d3):

</pre>



## links

[OpenStack: OVS Deep Dive ](http://openvswitch.org/slides/OpenStack-131107.pdf)