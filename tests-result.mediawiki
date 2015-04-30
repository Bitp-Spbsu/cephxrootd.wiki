== xrdcp results  ==
= xrdcp on xfs from local connect (VM-WN) =
<pre>
[zar@host-10-0-0-56 ~]$ xrdcp -v -f -R ~/test.img root://alice22.spbu.ru:1094//01/test.1G.img
Disabling apmon monitoring since env variable APMON_CONFIG was not found
[xrootd] Total 1024.00 MB       |====================| 100.00 % [92.9 MB/s]
[xrdcp] #################################################################
[xrdcp] # Source Name              : /home/zar/test.img
[xrdcp] # Destination Name         : root://alice22.spbu.ru:1094//01/test.1G.img
[xrdcp] # Data Copied [bytes]      : 1073741824
[xrdcp] # Realtime [s]             : 11.605000
[xrdcp] # Eff.Copy. Rate[MB/s]     : 92.524070
[xrdcp] #################################################################
[zar@host-10-0-0-56 ~]$
[zar@host-10-0-0-56 ~]$ time xrdcp -v -f -R ~/test.img root://alice22.spbu.ru:1094//01/test0.1G.img
Disabling apmon monitoring since env variable APMON_CONFIG was not found
[xrootd] Total 1024.00 MB       |====================| 100.00 % [98.5 MB/s]
[xrdcp] #################################################################
[xrdcp] # Source Name              : /home/zar/test.img
[xrdcp] # Destination Name         : root://alice22.spbu.ru:1094//01/test0.1G.img
[xrdcp] # Data Copied [bytes]      : 1073741824
[xrdcp] # Realtime [s]             : 10.984000
[xrdcp] # Eff.Copy. Rate[MB/s]     : 97.755086
[xrdcp] #################################################################

real    0m17.588s
user    0m1.249s
sys     0m3.825s
[zar@host-10-0-0-56 ~]$ time xrdcp -v -f -R ~/test.img root://alice22.spbu.ru:1094//01/test.local.1G.img
Disabling apmon monitoring since env variable APMON_CONFIG was not found
[xrootd] Total 1024.00 MB       |====================| 100.00 % [97.6 MB/s]
[xrdcp] #################################################################
[xrdcp] # Source Name              : /home/zar/test.img
[xrdcp] # Destination Name         : root://alice22.spbu.ru:1094//01/test.local.1G.img
[xrdcp] # Data Copied [bytes]      : 1073741824
[xrdcp] # Realtime [s]             : 11.067000
[xrdcp] # Eff.Copy. Rate[MB/s]     : 97.021938
[xrdcp] #################################################################

real    0m17.833s
user    0m1.168s
sys     0m2.745s
[zar@host-10-0-0-56 ~]$   
</pre>
Speed: 97.02193, 97.755086, 92.524070
= xrdcp on xfs from GW (VM-GW-SE) =
<pre>
[zar@host-10-0-0-56 ~]$ time xrdcp -v -f -R ~/test.img root://195.19.226.152:1094//01/test.GW.1G.img
Disabling apmon monitoring since env variable APMON_CONFIG was not found
[xrootd] Total 1024.00 MB       |====================| 100.00 % [100.9 MB/s]
[xrdcp] #################################################################
[xrdcp] # Source Name              : /home/zar/test.img
[xrdcp] # Destination Name         : root://195.19.226.152:1094//01/test.GW.1G.img
[xrdcp] # Data Copied [bytes]      : 1073741824
[xrdcp] # Realtime [s]             : 10.731000
[xrdcp] # Eff.Copy. Rate[MB/s]     : 100.059813
[xrdcp] #################################################################

real    0m11.166s
user    0m1.104s
sys     0m2.891s
[zar@host-10-0-0-56 ~]$ time xrdcp -v -f -R ~/test.img root://195.19.226.152:1094//01/test.GW.0.1G.img
Disabling apmon monitoring since env variable APMON_CONFIG was not found
[xrootd] Total 1024.00 MB       |====================| 100.00 % [98.3 MB/s]
[xrdcp] #################################################################
[xrdcp] # Source Name              : /home/zar/test.img
[xrdcp] # Destination Name         : root://195.19.226.152:1094//01/test.GW.0.1G.img
[xrdcp] # Data Copied [bytes]      : 1073741824
[xrdcp] # Realtime [s]             : 11.007000
[xrdcp] # Eff.Copy. Rate[MB/s]     : 97.550813
[xrdcp] #################################################################

real    0m11.084s
user    0m1.089s
sys     0m2.661s
[zar@host-10-0-0-56 ~]$ time xrdcp -v -f -R ~/test.img root://195.19.226.152:1094//01/test.GW.1.1G.img
Disabling apmon monitoring since env variable APMON_CONFIG was not found
[xrootd] Total 1024.00 MB       |====================| 100.00 % [86.5 MB/s]
[xrdcp] #################################################################
[xrdcp] # Source Name              : /home/zar/test.img
[xrdcp] # Destination Name         : root://195.19.226.152:1094//01/test.GW.1.1G.img
[xrdcp] # Data Copied [bytes]      : 1073741824
[xrdcp] # Realtime [s]             : 12.497000
[xrdcp] # Eff.Copy. Rate[MB/s]     : 85.919969
[xrdcp] #################################################################

real    0m13.828s
user    0m1.142s
sys     0m2.939s
[zar@host-10-0-0-56 ~]$   
</pre>
speed: 100.059813, 97.550813, 85.919969
= xrdcp on xfs on external SE (VM-GW--ext_SE) =
<pre>
[zar@host-10-0-0-56 ~]$ time xrdcp -v -f -R ~/test.img root://alice21.spbu.ru:1094//01/test.EXTERNAL.1G.img
Disabling apmon monitoring since env variable APMON_CONFIG was not found
[xrootd] Total 1024.00 MB       |====================| 100.00 % [100.6 MB/s]
[xrdcp] #################################################################
[xrdcp] # Source Name              : /home/zar/test.img
[xrdcp] # Destination Name         : root://alice21.spbu.ru:1094//01/test.EXTERNAL.1G.img
[xrdcp] # Data Copied [bytes]      : 1073741824
[xrdcp] # Realtime [s]             : 10.746000
[xrdcp] # Eff.Copy. Rate[MB/s]     : 99.920141
[xrdcp] #################################################################

real    0m12.797s
user    0m1.069s
sys     0m2.738s
[zar@host-10-0-0-56 ~]$ time xrdcp -v -f -R ~/test.img root://alice21.spbu.ru:1094//01/test.EXTERNAL.0.1G.img
Disabling apmon monitoring since env variable APMON_CONFIG was not found
[xrootd] Total 1024.00 MB       |====================| 100.00 % [98.8 MB/s]
[xrdcp] #################################################################
[xrdcp] # Source Name              : /home/zar/test.img
[xrdcp] # Destination Name         : root://alice21.spbu.ru:1094//01/test.EXTERNAL.0.1G.img
[xrdcp] # Data Copied [bytes]      : 1073741824
[xrdcp] # Realtime [s]             : 10.945000
[xrdcp] # Eff.Copy. Rate[MB/s]     : 98.103406
[xrdcp] #################################################################

real    0m12.640s
user    0m1.012s
sys     0m2.644s
[zar@host-10-0-0-56 ~]$ time xrdcp -v -f -R ~/test.img root://alice21.spbu.ru:1094//01/test.EXTERNAL.1.1G.img
Disabling apmon monitoring since env variable APMON_CONFIG was not found
[xrootd] Total 1024.00 MB       |====================| 100.00 % [98.0 MB/s]
[xrdcp] #################################################################
[xrdcp] # Source Name              : /home/zar/test.img
[xrdcp] # Destination Name         : root://alice21.spbu.ru:1094//01/test.EXTERNAL.1.1G.img
[xrdcp] # Data Copied [bytes]      : 1073741824
[xrdcp] # Realtime [s]             : 11.038000
[xrdcp] # Eff.Copy. Rate[MB/s]     : 97.276844
[xrdcp] #################################################################

real    0m12.445s
user    0m0.908s
sys     0m2.509s
[zar@host-10-0-0-56 ~]$
</pre>
Speed: 99.920141,98.103406,97.276844
