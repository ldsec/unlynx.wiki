# Running UnLynx

UnLynx can be split in different running instances. The _**protocols**_ specify individual elements/building blocks that compose our software tool and can be tested independently. The _**services**_ are the assembly of the different protocols into something that can provide different functionalities. The _**simulations**_ enable the simulation of each of our services or protocols under specific settings. Finally, the _**applications**_ use a real deployment of UnLynx to design a set of APIs than can be made available to potential users. There are 4 global parameters in `github.com/lca1/unlynx/lib/constants.go` that can be set before executing any of these instances.

* `TIME`           - `TIME` is true if we want to measure the time of computations.
* `PARALLELIZE`    - `PARALLELIZE` is true if we want to use multi-threading for computations.
* `VPARALLELIZE`   - `VPARALLELIZE` allows to choose the level of parallelization in the vector computations (>=1).
* `DIFFPRI`        - `DIFFPRI` enables the DRO protocol (Distributed Results Obfuscation).

## Protocols

For each different protocol a test is created (mostly for unit testing) that offers a small overview on how each block operates and ensures that the code executes as expected. Each instance can be directly run either by using an IDE ([IntelliJ IDEA](https://www.jetbrains.com/idea/)) or executing `go test`.

## Services

Similarly to the protocols, each of our services (default and i2b2) comes with a set of test functions that offer the possibility to run this secure sharing tool under specific testing scenarios. These can be carried out either by using and IDE or executing `go test`.

## Simulations

We can run UnLynx simulations in three different platforms: localhost (local machine), in [deterlab](https://www.isi.deterlab.net/index.php3) (a state-of-the-art scientific computing facility) and [ICCluster](http://install.iccluster.epfl.ch/Portal/) (an infrastructure that offers computing and storage services to EPFL researchers). Here we show how to run the simulations in your local machine.

For each simulation we have to specify its configuration parameters using the correspondent _.toml_ file. Check `github.com/lca1/unlynx/simul/runfiles` for examples. 

> e.g., the file _shuffling.toml_ allows the configuration of different simulation setting(s) for the shuffling protocol. 

If `TIME` is enabled you can check the time measurements for the computation by looking at the correspondent _.csv_ file in `github.com/lca1/unlynx/simul/test_data`.

> e.g., the file _shuffling.csv_ stores all the time measurements taken during the execution of a shuffling simulation. 

To ease out the task of parsing the time measurements you can simply run `github.com/lca1/unlynx/simul/test_data/time_data/parse_time_data_test.go` after setting up the constants `filename_read`, `filename_write`, `filename_toml`.

### Localhost
```bash
cd $GOPATH/src/lca1/unlynx/simul
go build		
./simul runfiles/unlynx.toml
```
## Applications

Each application defines a set of APIs and deployment steps to install UnLynx in multiple conodes. This can either be done locally (for testing purposes) by simply executing `test.sh`, or **in any other set of machines**, if they are able to communicate among each other.

**1.** Depending on the architecture of the linux servers being used (default is amd64) execute:
```bash
./compileLinux.sh
```
**2.** Copy the executable and example data files to each server
```bash
scp $GOPATH/github.com/lca1/unlynx/app/default/unlynx .
scp $GOPATH/github.com/lca1/unlynx/app/default/unlynx_test_data.txt .
```
> NOTE. To generate random data just have a look at: 
>             
>      github.com/lca1/unlynx/services/data/handle_data_test.go

**3.** For each server run a "server setup" and follow the installation guide
```bash
./unlynx server setup
```

**4.** Create in your client machine (the one that will act as your client) 
   a group.toml and append the content of all the public.toml files 
   created during each setup.

**5.** Start each UnLynx conode
```bash
./unlynx server -c private.toml
```
**6.** Run a query, for example:
```bash
./unlynx -d 1 -f group.toml -s "{s0, s1}" -w "{w0, 1, w1, 1}" -p "(v0 == v1 && v2 == v3)" -g "{g0, g1, g2}"
```
What each flag stands for:
* `-d` = debug level; 
* `-f` = group definition file; 
* `-s` = select attributes; 
* `-w` = where attributes + values; 
* `-p` = query predicate; 
* `-g` = group by attributes

