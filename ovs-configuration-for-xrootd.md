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
