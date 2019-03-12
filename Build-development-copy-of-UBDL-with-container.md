The `ubdl` container [described here](https://github.com/larbys/larbys-container) has a copy of the built `ubdl` code in it already.

However, that copy is read-only, and often you want to build your own copy in order to do development on various pieces.  What we'll do then, is use the fact that the container has all of the dependencies the `ubdl` code needs and build inside of the container.

You can use either `docker` or `singularity` to do this. There are pros/cons to both.  `docker` is probably easier to install on OS X. Also, you can modify the contents in the container (when running as root inside of it.) However, `singularity` is the container framework used on the Tufts cluster.

# docker

# singularity

First, get a copy via

    singularity pull shub://LArbys/larbys-containers:ubdldev

