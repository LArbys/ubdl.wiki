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
[twongj01@fastx-dev ubdlserver]$ squeue | grep ubdl_ser
  37743758       gpu ubdl_ser twongj01  R       0:07      1 pgpu02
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
twongj01@meitner:/media/disk1/larbys/py3_ubdl$ python
Python 3.5.2 (default, Nov 12 2018, 13:43:14) 
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
(CRTL+D) to exit python
```

```
twongj01@meitner:/media/disk1/larbys/py3_ubdl$ which root
/usr/local/root6-python3/bin/root
```

Then go to the mask rcnn folder and setup the environment for this worker application.

```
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

Example run command:

```
python start_ublarcvserver_ubmrcnn_worker.py -w $PWD -l worker.log -d -m 0 -p 0 -b 1 -t fastx-dev.cluster.tufts.edu -u twongj01 tcp://10.246.81.72:6000
```

It should ask for your ssh password to fastx-dev.

Check the log to see things are working:

```
twongj01@meitner:/media/disk1/larbys/py3_ubdl/ublarcvserver/app/ubmrcnn$ tail -f worker.log 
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