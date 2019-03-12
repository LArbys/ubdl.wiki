last edit: 3/10/2019

# Getting started

First, you either have to build the entirety of the `ubdl` repository or use the ubdl container.

For this tutorial page, we will assume you are using the container. The instructions, however, are similar. 
 Mostly instead of being in `/usr/local/ubdl`, the scripts we refer to will just be wherever you put the `ubdl` repository. The biggest difference is making sure the dependencies are installed and having the scripts point to them.  In the container, all of this will be done for you. Note, also, that on the Tufts cluster, you will often be running the code in a container.

You can get the container following the instructions in the [larbys-containers](https://github.com/larbys/larbys-containers) repo. Or you can download it from either:

docker

    docker pull larbys/ubdl:dev

or singularity hub

    singularity pull shub://LArbys/larbys-containers:ubdldev

The (singularity) container is also on the Tufts cluster at

    /cluster/tufts/wongjiradlab/larbys/larbys-containers/

# Introduction

Running SSNet using the `USSNet` server tools involves running three pieces:

* one or more workers: the workers receive sets of images, send them through the network, and replies with images containing the network predictions
* the broker: the broker acts as a middle-man/coordinator by taking client requests for jobs and tracking workers to which to send jobs.
* clients: clients open a larcv root file (and larlite opreco file), and for each entry: read the images from the file, crops out the parts we want to pass through ssnet, sends the images to the broker, gets back the network output, and stores the output back into an output larcv file.

The client, broker, and workers can be running on completely different machines.  This allows us to distribute the SSNet workload across many different machines with GPUs.  Also, the workers can come and go as needed (or if fails and restarts). This helps in making the system more stable and flexible.

# Starting up the containers

## docker

If you are running the docker image, you start up a new container differently if you are planning to have it run the broker versus either the worker and client.  

For the `broker`, we need to give the container a port to listen to for clients and workers to talk to it. If we decide to assign port 8080 for both the container and host, we'd do something like

    docker run -it -p 8080:8080 -v /tmp:/tmp larbys/ubdl:dev

Included is the flag `-v /tmp:/tmp` used to bind the host `/tmp` folder to the container's `/tmp` folder. This way you can have the container dump out a log file you can check.

For a `worker`, you do not need to assign a port (I don't think). So we simply use:

    docker run -it -v /tmp:/tmp larbys/ubdl:dev

Finally, for the client, you want to run as a user (above runs as `root` inside the container), so that any files you make belongs to you:

    docker run -it -v /tmp:/tmp --user $(id -u):$(id -g) larbys/ubdl:dev
 

If you are setting up a broker or worker (or maybe even the client), you will start them up (instructions below), and then want to detach from the container, while leaving the container and the programs up and running. 

To detach from a container, use:  `CRTL+P`, `CRTL+Q`

You can see that your container (or any other container) is still running by:

    docker ps

You'll see something like the following:
```
$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS                    NAMES
1e928ebea489        larbys/ubdl:dev     "/bin/bash"         4 hours ago         Up 4 hours          X.X.X.X:YYYY->YYYY/tcp   eager_hertz
```

If you want to see stopped containers

    docker ps -a

To reattach to the container if it's still running, use

    docker attach eager_hertz

where, of course, the label `eager_hertz` will be different for your container.

If you had stopped the container for whatever reason (you leave the container using `exit` or CRTL+D), you have to restart the container before reattching

    docker start eager_hertz
    docker attach eager_hertz

# Setting up the shell to run the code

To set up the environment variables in all cases, we do

    cd /usr/local/ubdl/scripts
    source setenv_ublarcvserver.sh

You will see the following at the end

```
Ready to go.
 Run ./start_ublarcvserver_broker.py to start the server
 Run ./start_ubssnet_worker.py to start a worker
 Run ./start_ubssnet_client.py to start a client
```

You might also see a warning to download the weights file. You only need to do that if you are using the container to run a worker. To do that

    cd ../ublarcvserver/networks/pytorch-uresnet/weights
    source get_weights.sh $USER

# Running the code

## running the broker

Assuming you used the port `8080` when starting the container for the broker, do

    cd /usr/local/ubdl/scripts/
    ./start_ublarcvserver_broker.py -l /tmp/server.log 8080

Of course, change `8080` to the port you used.

You can check if the broker is running by checking the log, you'll see something like

```
$ cat /tmp/server.log 
INFO:main:Starting the broker at tcp://*:8080
INFO:ublarcvserver.majortomo.broker:MDP Broker starting up
INFO:ublarcvserver.majortomo.broker:Broker listening on tcp://*:8080
DEBUG:ublarcvserver.majortomo.broker:Got message of 5 frames
INFO:ublarcvserver.majortomo.broker:Got READY from worker: 1804289383
DEBUG:ublarcvserver.majortomo.broker:Got message of 5 frames
INFO:ublarcvserver.majortomo.broker:Got READY from worker: 1804289384
DEBUG:ublarcvserver.majortomo.broker:Got message of 5 frames
INFO:ublarcvserver.majortomo.broker:Got READY from worker: 1804289385
DEBUG:ublarcvserver.majortomo.broker:Got message of 4 frames
```

Note that the extra `DEBUG` info is only printed if you use the flag `-d` in the start broker command.

For reference, here is the help from the server command:

```
$ ./start_ublarcvserver_broker.py -h
usage: start_ublarcvserver_broker.py [-h] [-l LOGFILE] [-d] port

positional arguments:
  port                  port the broker will listen on

optional arguments:
  -h, --help            show this help message and exit
  -l LOGFILE, --logfile LOGFILE
                        where the log file is writen to
  -d, --debug           set logger level to debug
```

## running a worker

    cd /usr/local/ubdl/scripts
    ./start_ublarcvserver_worker.py -l /tmp/worker.log tcp://X.X.X.X:8080

Where `X.X.X.X` is the IP-address of the broker machine, and `8080` is the port the broker is listening on.

There are a number of options for the worker. Mainly one can choose to set if the network is run on the GPU or CPU using `-m cuda` or `-m cpu`, respectively.  You can also change the batch size (default=`1`) and the number of workers to launch (default=`1`).

Note that workers are created in sets of three, one for each plane.

For reference, the arguments are listed below:

```
$ ./start_ublarcvserver_worker.py -h
usage: start_ublarcvserver_worker.py [-h] [-l LOGFILE] [-d] [-w WEIGHTS_DIR]
                                     [-m MODE] [-b BATCH_SIZE]
                                     [-n NUM_WORKERS]
                                     brokeraddr

positional arguments:
  brokeraddr            Broker Address

optional arguments:
  -h, --help            show this help message and exit
  -l LOGFILE, --logfile LOGFILE
                        where the log file is writen to
  -d, --debug           set logger level to debug
  -w WEIGHTS_DIR, --weights-dir WEIGHTS_DIR
                        directory where weights can be found
  -m MODE, --mode MODE  run with device. either 'cuda' or 'cpu'
  -b BATCH_SIZE, --batch-size BATCH_SIZE
                        batch size for each worker
  -n NUM_WORKERS, --num_workers NUM_WORKERS
                        number of workers to launch

```
## running a client
 
The input to a client job is

* `supera` larcv file: this contains the wire values in image format. usually, this means there is the tree `image2d_wire_tree` in the file
* `opreco` larlite file: this contains the optical flashes. The client, as written, uses the location of the optical flashes occuring in-time with the beam to define the regions of the image that will be sent to the workers for ssnet to process. The tree it looks for is `opflash_simpleFlashBeam_tree`.

If you can connect to the broker machine without ssh, run

    python run_ubssnet_client.py -o [myoutput.root] tcp://[brokeraddress]:[port] [supera.root] [opreco.root]

where everything in brackets (`[]`) depends on your setup.

If you have to connect to the broker machine via `ssh` (or some machine that can see the broker machine), use

    python run_ubssnet_client.py -t [sshmachine] -u [sshusername] -o [myoutput.root] tcp://[brokeraddress]:[port] [supera.root] [opreco.root]

Here is the full argument list.

NOTE: if your input supera file is made using `larcv1` tools, you NEED to supply the `-r` flag.  `larcv1` files store the data such that the values in the row dimensions proceeds in reverse-time order.  By using `-r`, after the image is read in, the rows are reversed to put them into forward-time order, which is now the standard. Anything made at FNAL will be old `larcv1` format and will be in reverse-time order.

```
twongjirad@blade:~/working/larbys/ubdl/scripts$ python run_ubssnet_client.py -h
usage: run_ubssnet_client.py [-h] -o OUTPUT [-l LOGFILE] [-d] [-t SSH_TUNNEL]
                             [-u SSH_USER] [-a ADC] [-p OPFLASH] [-r]
                             brokeraddr supera opreco

positional arguments:
  brokeraddr            Broker Address
  supera                input larcv supera file
  opreco                input larlite opreco file

optional arguments:
  -h, --help            show this help message and exit
  -o OUTPUT, --output OUTPUT
                        output file
  -l LOGFILE, --logfile LOGFILE
                        where the log file is writen to
  -d, --debug           set logger level to debug
  -t SSH_TUNNEL, --ssh-tunnel SSH_TUNNEL
                        Tunnel using SSH through the given address
  -u SSH_USER, --ssh-user SSH_USER
                        username for ssh tunnel command
  -a ADC, --adc ADC     ADC image producer name
  -p OPFLASH, --opflash OPFLASH
                        opflash producer name
  -r, --tick-backwards  larcv images stored in tick-backwards format. typical
                        for older files.
```
