Set varible in nova.conf:

`# A list of APIs to enable by default (list value)`  
`#enabled_apis=ec2,osapi_compute,metadata`  
`enabled_apis=ec2,osapi_compute,metadata`  


Restart openstack services and check nova_ec2 service:  

`# keystone service-list`  
`+----------------------------------+------------+-----------+------------------------------+`  
`|                id                |    name    |    type   |         description          |`  
`+----------------------------------+------------+-----------+------------------------------+`  
`| cddd054477c84e4887e6935f15f11754 | ceilometer |  metering |  Openstack Metering Service  |`  
`| c6517ae30c5a4aed9ebab1a729ee1b2e |   cinder   |   volume  |        Cinder Service        |`  
`| 48a1a02e22ea455198da1bc410f11666 |  cinderv2  |  volumev2 |      Cinder Service v2       |`  
`| 1770a9e9e6674cccb6785d3f3969eee1 |   glance   |   image   |   Openstack Image Service    |`  
`| dce04066a49847f99e95e83b7bdf1ce9 |  keystone  |  identity |  OpenStack Identity Service  |`  
`| f76ecbc837ac4eb082e914dc1cd64bc0 |  neutron   |  network  |  Neutron Networking Service  |`  
`| fa28b9b713204ea982502a4ba758783b |    nova    |  compute  |  Openstack Compute Service   |`  
**`| 507125c1e92940b98d74dfa86531f3ca |  nova_ec2  |    ec2    |         EC2 Service          |`**    
`| 5ea58b2e2e674544ac960e5a68872c1e |   novav3   | computev3 | Openstack Compute Service v3 |`  
`+----------------------------------+------------+-----------+------------------------------+`  
