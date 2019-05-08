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

