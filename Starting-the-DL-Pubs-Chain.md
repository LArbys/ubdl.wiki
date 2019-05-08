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



