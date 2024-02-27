To compile and test DUNE out-of-the-box a docker solution is provided.

## Prerequisites
Get Docker and Docker Compose [here](https://docs.docker.com/engine/install/ubuntu/#install-using-the-convenience-script).

## Compiling
This tutorial assumes you have read the previous tutorial [[Obtaining the Source Code]].

1. Create a dedicated folder for DUNE's compiled binaries:

```sh
mkdir $HOME/dune/build
```

2. Go into the docker directory inside the DUNE's source.

```sh
cd $HOME/dune/dune/docker
```

3. Run container and enter shell.
```sh
docker run -i -a stdin -a stdout -v $HOME/dune/dune/:/dune/source -v $HOME/dune/build/:/dune/build -t dune
```

Compile DUNE.

```sh
cmake ../source
make -j$(nproc)
```

## Docker Compose
If you have docker compose you simply run:

```sh
    cd DUNE_SRC/docker
    docker compose run dune
    cmake ../source
    make -j$(nproc)
```

## Running
`./dune -c lauv-noptilus-1 -p Simulation`