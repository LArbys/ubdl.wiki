The machine to start the PUBS process is fastx. Login to `fastx-dev.cluster.tufts.edu`.

last update: 5/8/19 (tmw)

# Steps (explanations below)

* Pre-step: check the pubs daemon log
* Start the server
* Start the various workers
* Start the daemon
* Start the various PUBs client processes

## Check the pubs daemon log

The goal is to confirm if the PUBs daemon is on or off.
Just a good thing to know before starting.

```
cd /cluster/tufts/wongjiradlab/larbys/publog/
tail -n 100 proc_daemon.log
```

If the daemon is OFF you'll see something like this

```
...
[ INFO    ] daemon (L: 528) >> {routine}  serverssnetv2_mcc9tag2_nueintrinsic_corsika returned 0 @ 2019-04-28 12:50:04
[ INFO    ] daemon (L: 525) >> {routine}  Clearing mcc8v7_bnb_overlay_p00_maskrcnn @ 2019-04-28 12:50:04
[ INFO    ] daemon (L: 528) >> {routine}  mcc8v7_bnb_overlay_p00_maskrcnn returned 0 @ 2019-04-28 12:50:04
[ WARNING ] daemon (L: 449) >> {routine} Exceeded pre-defined lifetime. Exiting...
[ INFO    ] daemon (L: 372) >> {finish} Program exit: waiting 120 [sec] for all projects to end...
[ INFO    ] daemon (L: 387) >> {finish} All projects finished gracefully.
```

Otherwise, you will not see the last three lines.


## Start the server

### Check if its already running
Probably, the first thing to do is check if server is running (multiple servers probably mean chaos).
We dump out the list of jobs and grep for the broker name.

```
squeue | grep ubdl_se
```

### Start the server

The server scripts are here:

```
/cluster/tufts/wongjiradlab/larbys/pubs/dlleepubs/ubdlserver
```

To start

```
cd /cluster/tufts/wongjiradlab/larbys/pubs/dlleepubs/ubdlserver
rm ubdl_server.log
sbatch submit_broker.sh
```

You can check if it's running by:

```
[username@fastx-dev ubdlserver]$ squeue | grep ubdl_ser
  37743758       gpu ubdl_ser username  R       0:07      1 pgpu02
```

note, if you cannot get a job slot, you can change the machine (but that requires updating worker scripts to use the IP address of the new server machine.)

IP addresses are

| Machine | IP address |
| ------- | ------------- | 
| pgpu02  | 10.246.81.72 |
| pgpu03  | 10.246.81.73 | 

Update the timestamp for the broker start. Client jobs (should) check this so that they do not submit jobs when the worker and broker are down.

edit: `ubdlserver_broker_start.txt`

You should put in a date and time that looks like:

```
Wed, 8 May 2019 14:00:00 -0400
```

## Start the workers

### MaskRCNN

These workers are currently working on Meitner.

Log into Meitner.

You'll want to run a job in screen so the process persists: `screen`

First, go the shared code directory and setup ubdl (for python3)
```
cd /media/disk1/larbys/py3_ubdl
source setenv_meitner.sh
source configure.sh
```

The setup script should have made your python version default to 3.5.2 and your root point to the one built
against python3. 

To check:

```
username@meitner:/media/disk1/larbys/py3_ubdl$ python
Python 3.5.2 (default, Nov 12 2018, 13:43:14) 
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
(CRTL+D) to exit python
```

```
username@meitner:/media/disk1/larbys/py3_ubdl$ which root
/usr/local/root6-python3/bin/root
```

Then go to the mask rcnn folder and setup the environment for this worker application.

```

cd  /media/disk1/larbys/py3_ubdl/ublarcvserver
source configure.sh
cd /media/disk1/larbys/py3_ubdl/ublarcvserver/app/ubmrcnn
source setenv.sh
```

Then you should be able to run a worker.
Note, that to pick the gpu, we currently hack the visible devices that pytorch can see.

The options for the worker program are:

```
usage: start_ublarcvserver_ubmrcnn_worker.py [-h] [-l LOGFILE] [-d]
                                             [-w WEIGHTS_DIR] [-m MODE]
                                             [-b BATCH_SIZE] [-n NUM_WORKERS]
                                             [-t SSH_TUNNEL] [-u SSH_USER]
                                             [-p PLANE]
                                             brokeraddr
```

Example run command below. Remember to set the logfile name, GPU ID (`-m`), and plane (`-p`). Also change my username to your username (Tufts username and password).

```
python start_ublarcvserver_ubmrcnn_worker.py -w $PWD -l worker_p0.log -d -m 0 -p 0 -b 1 -t fastx-dev.cluster.tufts.edu -u username tcp://10.246.81.72:6000
```

It should ask for your ssh password to fastx-dev.

Check the log to see things are working:

```
username@meitner:/media/disk1/larbys/py3_ubdl/ublarcvserver/app/ubmrcnn$ tail -f worker.log 
...
DEBUG:b'ubmrcnn_plane0':0:Got heartbeat message from broker
DEBUG:b'ubmrcnn_plane0':0:Got message of 3 frames
DEBUG:b'ubmrcnn_plane0':0:Got heartbeat message from broker
DEBUG:b'ubmrcnn_plane0':0:Sending HEARTBEAT to broker
DEBUG:b'ubmrcnn_plane0':0:Receive timed out after 2500 ms
DEBUG:b'ubmrcnn_plane0':0:Sending HEARTBEAT to broker
DEBUG:b'ubmrcnn_plane0':0:Got message of 3 frames
DEBUG:b'ubmrcnn_plane0':0:Got heartbeat message from broker
```

Also good to check `nvidia-smi` to see the job on the GPU

```
username@meitner:/media/disk1/larbys/py3_ubdl/ublarcvserver/app/ubmrcnn$ nvidia-smi 
Wed May  8 14:59:05 2019       
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 418.39       Driver Version: 418.39       CUDA Version: 10.1     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  GeForce GTX 108...  Off  | 00000000:01:00.0  On |                  N/A |
|  0%   32C    P8    12W / 250W |     30MiB / 11174MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+
|   1  GeForce GTX 108...  Off  | 00000000:02:00.0 Off |                  N/A |
|  0%   32C    P8    10W / 250W |      2MiB / 11178MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+
|   2  GeForce RTX 208...  Off  | 00000000:03:00.0 Off |                  N/A |
| 41%   32C    P8    33W / 260W |    988MiB / 10989MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+
                                                                               
+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|    0      6027      G   /usr/lib/xorg/Xorg                            27MiB |
|    2       589      C   python3                                      977MiB |
+-----------------------------------------------------------------------------+
```

It's on gpu2 taking up 988 Mb for now (will get larger when job goes through).

Now lets start the other workers.  Remember to put one plane per one gpu for now. You need to change the `-m` and `-p` arguments for the GPU and plane, respectively.

Start a new screen (CTRL+A, C)
```
cd /media/disk1/larbys/py3_ubdl
source meitner_setenv.sh
source configure.sh
cd ublarcvserver
source configure.sh
cd app/ubmrcnn
source setenv.sh
python start_ublarcvserver_ubmrcnn_worker.py -w $PWD -l worker_p1.log -d -m 1 -p 1 -b 1 -t fastx-dev.cluster.tufts.edu -u username tcp://10.246.81.72:6000
```

for plane 2, replace the last command with:

```
python start_ublarcvserver_ubmrcnn_worker.py -w $PWD -l worker_p2.log -d -m 2 -p 2 -b 1 -t fastx-dev.cluster.tufts.edu -u username tcp://10.246.81.72:6000
```

### Run the client

Go back to fast-x.

First, make sure you setup access to the PUBs database.

```
cd /cluster/tufts/wongjiradlab/larbys/pubs
source setup_dlleepubs_procdb.sh 
Setting up PUBS for non-uboonepro account...
No special setup done for the server fastx-dev
```

Note if you have not setup postgresql certificates for nudot, you will get a permissions error.
To test your permissions run:

```
psql -h nudot.lns.mit.edu -U tufts-pubs procdb_test
```

You'll get a FATAL ERROR if not setup. To setup your certs (ask Taritree or someone on slack).

Go to the PUBs database.

Check that your job is running. For example, we can check which jobs are active for the 
processes going through the `mcc9v12_intrinsicoverlay` dataset.

```
cd /cluster/tufts/wongjiradlab/larbys/pubs
./bin/list_projects | grep mcc9v12
Project  : serverssnetv2_mcc9v12_intrinsicoverlay
Command  : python dlleepubs/serverssnet/run_process_serverssnetv2.py serverssnetv2_mcc9v12_intrinsicoverlay
RunTable : mcc9v12_intrinsicoverlay
SOURCE_PROJECT => taggerv2_mcc9v12_intrinsicoverlay
FILETABLE => mcc9v12_intrinsicoverlay_paths
GRID_WORKDIR => /cluster/kappa/90-days-archive/wongjiradlab/larbys/grid_work_dir/serverssnetv2_mcc9v12_intrinsicoverlay
OUTDIR => /cluster/kappa/90-days-archive/wongjiradlab/larbys/data/db/mcc9v12_intrinsicoverlay/stage1
```

We want to see a project with the name `mrcncc`, which is not here, so it is off.

To enable:

```
./sbin/pmod_enable mrcnn_mcc9v12_intrinsicoverlay 1
```

This ought to activate the Mask R-CNN client jobs for the sample. Check again:

```
Project  : mrcnn_mcc9v12_intrinsicoverlay
Command  : python dlleepubs/ubdlserver/run_process_mrcnn.py mrcnn_mcc9v12_intrinsicoverlay
RunTable : mcc9v12_intrinsicoverlay
SOURCE_PROJECT => xferinput_mcc9v12_intrinsicoverlay
FILETABLE => mcc9v12_intrinsicoverlay_paths
GRID_WORKDIR => /cluster/tufts/wongjiradlab/larbys/grid_work_dir/mrcnn_mcc9v12_intrinsicoverlay
OUTDIR => /cluster/tufts/wongjiradlab/larbys/data/db/mcc9v12_intrinsicoverlay/ubdlserver
Project  : serverssnetv2_mcc9v12_intrinsicoverlay
Command  : python dlleepubs/serverssnet/run_process_serverssnetv2.py serverssnetv2_mcc9v12_intrinsicoverlay
RunTable : mcc9v12_intrinsicoverlay
SOURCE_PROJECT => taggerv2_mcc9v12_intrinsicoverlay
FILETABLE => mcc9v12_intrinsicoverlay_paths
GRID_WORKDIR => /cluster/kappa/90-days-archive/wongjiradlab/larbys/grid_work_dir/serverssnetv2_mcc9v12_intrinsicoverlay
OUTDIR => /cluster/kappa/90-days-archive/wongjiradlab/larbys/data/db/mcc9v12_intrinsicoverlay/stage1
```