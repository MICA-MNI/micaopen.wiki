Computing in MICA. We currently have the following workstations. 

| **Name**  | **ip address**  | **threads** | **login** |
|:---------:|:---------------:|:-------:|:---------:|
| varro     | 132.206.178.105 |    48   | x2go      |
| paris     | 132.206.178.121 |    40   | x2go      |
| oncilla   | 132.206.178.132 |    40   | x2go      |
| varrius   | 132.206.178.104 |    40   | nomachine |
| venice    | 132.206.178.155 |    20   | x2go      |
| valentine | 132.206.178.156 |    20   | nomachine |
| cassio    | 132.206.178.141 |    48   | x2go      |
| emilia    | 132.206.178.159 |    32   | nomachine |
| fladgate  | 132.206.178.152 |    40   | x2go      |
| montano   | 132.206.178.157 |    32   | x2go      |
| yeatman   | 132.206.178.153 |    40   | nomachine |
| peto      | 132.206.178.228 |    96   | nomachine |
| percy     | 132.206.178.227 |    96   | nomachine |
| Myst1     | 132.206.178.000 |    --   | x2go      |
| Myst2     | 132.206.178.000 |    --   | x2go      |


You can log into the workstations physically, or remotely via ssh/x2go/nomachine. When outside the Bic, you may need to first need to login to login (e.g. ssh -X username@login.bic.mni.mcgill.ca) and can then login to one of the labs computers. All computers are also part of mica.q so you can run distributed jobs on the threads offered by the workstations. 

A few of the the workstations (yeatman, fladgate, oncilla, peto, percy) have RAIDs 
+ fladgate 15 TB
+ yeatman 15 TB
+ oncilla 15TB
+ peto 15 TB
+ perci 15TB

Network-disk space is on /data/mica{1|2|3}/. These disks should be used for R+W when running things through all.q 
+ /data/mica1/ 2TB 
+ /data/mica2/ 15TB
+ /data/mica3/ 15TB 


