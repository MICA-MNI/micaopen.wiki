Computing in MICA. We currently have the following workstations. 

| **Name**  | **threads** | **memory** | **RAID** | **GPU** |
|:---------:|:-----------:|:----------:|:--------:|:-------:|
| varro     |    48       | 264GB      |          | 12GB    |
| paris     |    40       | 132GB      |          | 3GB     |
| oncilla   |    40       | 132GB      | 15TB     | 3GB     |
| varrius   |    40       | 132GB      |          | 6GB     |
| venice    |    20       | 132GB      |          | 8GB     |
| valentine |    20       | 132GB      |          | 8GB     |
| cassio    |    48       | 264GB      | 15TB     | 12GB    |
| emilia    |    32       | 66GB       |          | 2GB     |
| fladgate  |    40       | 132GB      | 15TB     | 2GB     |
| montano   |    32       | 66GB       |          | 2GB     |
| yeatman   |    40       | 66GB       | 15TB     | 2GB     |
| peto      |    96       | 232GB      | 15TB     | 8GB     |
| percy     |    96       | 246GB      | 15TB     | 8GB     |
| bb-comp   |    96       | 264GB      |          | ---     |
| bb-compx-01|    96       | 264GB      |          | ---     |
| bb-compx-02|    96       | 264GB      |          | ---     |
| bb-compx-03|    96       | 264GB      |          | ---     |
| bb-compx-03|    96       | 264GB      |          | ---     |
| bb-compxg-01|    96       | 264GB      |          |8x50GB|
NOTE: `bb-comp` is also called `varro`


You can log into the workstations physically, or remotely via ssh/x2go/nomachine. Note that nomachine locks out other users (except via ssh). When outside the BIC, you may need to first need to login to [McGill's VPN](https://mcgill.service-now.com/itportal?id=kb_article_view&sysparm_article=KB0010687) and can then login to one of the lab computers. Login addresses are [USER]@[NAME].bic-wks.mni.mcgill.ca (for example, jordand@cassio.bic-wks.mni.mcgill.ca)

For [cluster jobs](https://www.bic.mni.mcgill.ca/Services/HowToUseSgeBatch), all computers are also part of mica.q so you can run distributed jobs on the threads offered by the workstations. 

Network-disk space is on /data/mica{1|2|3}/. These disks should be used for R+W when running things through all.q 
+ /data/mica1/ 5TB  -- generally for software that is shared across the lab
+ /data/mica2/ 15TB -- generally deprecated now
+ /data/mica3/ 43TB -- generally for clean raw+preprocessed BIDS data (please do not write to here unless your pipeline is finalized and you wish to share it, use a local RAID instead)

## NEW - flexible remote desktops on bb-comp

We have noMachine licenses to support up to 4 simultaneous remote desktop sessions on bb-compxg-01 (the subnode where GPUs are mounted). 

This could be especially helpful to act as small/flex workstation, e.g., for summer students or people in the lab who don't have their own dedicated workstation. They can connect via the spare laptops that are currently in mainland (there are 2 unused; could also use a testing laptop when they are not already in-use. Login to these laptops using your FULL mcgill email address & password). In principle anybody in the Bernhardt group can also connect, which could be useful if you want to make use of bb-comp's GPUs while also interactively viewing files. Here are the steps on how to connect:

0. Make sure you are on the McGill VPN (even if you are on the McGill wifi!)
1. Launch NoMachine client (from a lab laptop on the McGill wifi, or from your own PC)
2. Connect to [bb-compxg-01.bic-node.mni.mcgill.ca](http://bb-compxg-01.bic-node.mni.mcgill.ca/), Port 22, using SSH protocol (note this is different from other remote desktop connections!) with your usual BIC username & password
3. Create a "New Desktop". There are a few options available here, I recommend "Ubuntu virtual desktop" with Debian, but these are really just aesthetic choices that will affect how the layout looks
4. Your "New Desktop" will persist even after you close NoMachine, so if you don't plan to reconnect for a long time consider terminating your desktop after by logging out before closing nomachine

As always, it is recommended to save your projects on a local RAID, which is /export03/data on bb-comp. You can also access the lab shared systems (e.g. /data/mica3). You should also be able to access other local raids (so long as they are shared), for example, /host/cassio/export03/data from bb-comp, and vice-versa (e.g. from cassio I can ls /host/bb-compxg-01/export03/data/jordand).

## SGE / qsub tips

### Network accessibility 

`qsub` requires network-accessible drives to read/write. These can be network drives like `/data` or local RAIDs with network visibility like `/host/bb-compx-01/export03`. However, network speeds severely limit processing time when there are many files to read/write. Thus it can be a good idea to use your `qsub` host's local RAID, often `/export01` or `/export02`. Ensure you are requesting a host with these available, for example, include the qsub flags: `-l hostname=bb-compx-01` or `-l hostname=bb-comp*`. An example of how to do this might look like this:

`qsub -l hostname=bb-compx-01 myscript.sh`

, where myscript contains:
```
# stage-in
rsync -avz /data/mica3/BIDS_MICs/derivatives/micapipe_v0.2.0/sub-HC001/anat \
    /export02/micapipe_v0.2.0/sub-HC001/anat
# run
hippunfold /export02/micapipe_v0.2.0 /export02/hippunfold_v1.3.0 participant \
    --filter T1w space=nativepro --cores all
# stage-out
rsync -avz /export02/hippunfold_v1.3.0/hippunfold/sub-HC001 \
    /data/mica3/BIDS_MICs/derivatives/hippunfold_v1.3.0/hippunfold/sub-HC001
# garbage collection
rm -rf export02/hippunfold_v1.3.0
```

### Temporary storage

A second common issue is `/tmp` fills up, causing jobs to fail and sometimes preventing other applications from launching. We can clean this out periodically, and good programs should empty their files from there when done, but you can also avoid this by pointing to a large filesystem:

`export TMPDIR=/export03/data/tmp`

This filesystem can still fill up! So ensure you are collecting your garbage. Also remember that if you `qsub` into another machine then this directory might not exist, so you may want to explicitly define `TMPDIR` in your own code.