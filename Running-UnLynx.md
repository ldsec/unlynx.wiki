# Running UnLynx

UnLynx can be split in different running instances. The _**protocols**_ specify individual elements/building blocks that compose our software tool and can be tested independently. The _**services**_ are the assembly of the different protocols into something that can provide different functionalities. The _**simulations**_ enable the simulation of each of our services or protocols under specific settings. Finally, the _**applications**_ use a real deployment of UnLynx to design a set of APIs than can be made available to potential users. There are 4 global parameters in `github.com/JoaoAndreSa/MedCo/lib/constants.go` that can be set before executing any of these instances.

* `TIME`           - `TIME` is true if we want to measure the time of computations.
* `PARALLELIZE`    - `PARALLELIZE` is true if we want to use multi-threading for computations.
* `VPARALLELIZE`   - `VPARALLELIZE` allows to choose the level of parallelization in the vector computations (>=1).
* `DIFFPRI`        - `DIFFPRI` enables the DRO protocol (Distributed Results Obfuscation).

## Protocols

For each different protocol a test is created (mostly for unit testing) that offers a small overview on how each block operates and ensures that the code executes as expected. Each instance can be directly run either by using an IDE ([IntelliJ IDEA](https://www.jetbrains.com/idea/)) or executing `go test`.

## Services

Similarly to the protocols, each of our services (default and i2b2) comes with a set of test functions that offer the possibility to run this secure sharing tool under specific testing scenarios. These can be carried out either by using and IDE or executing `go test`.

## Simulations

We can run UnLynx simulations in three different platforms: localhost (local machine), in [deterlab](https://www.isi.deterlab.net/index.php3) (a state-of-the-art scientific computing facility) and [ICCluster](http://install.iccluster.epfl.ch/Portal/) (an infrastructure that offers computing and storage services to EPFL researchers). 

For each simulation we have to specify its configuration parameters using the correspondent _.toml_ file. Check `github.com/JoaoAndreSa/MedCo/simul/runfiles` for examples. 

> The file _shuffling.toml_ allows the configuration of different simulation setting(s) for the shuffling protocol. 

If `TIME` is enabled you can check the time measurements for the computation by looking at the correspondent _.csv_ file in `github.com/JoaoAndreSa/MedCo/simul/test_data`.

> The file _shuffling.csv_ stores all the time measurements taken during the execution of a shuffling simulation. 

To ease out the task of parsing the time measurements you can simply run `github.com/JoaoAndreSa/MedCo/simul/test_data/time_data/parse_time_data_test.go` after setting up the constants `filename_read`, `filename_write`, `filename_toml`.

### Localhost
```
1. Execute inside simul/ : 
     ./simul -platform localhost [-debug 1] runfiles/xxxxx.toml
```

### Deterlab
```
1. Access deterlab website:
     https://www.isi.deterlab.net/index.php/

/------ new member ------/

    1a. choose "Join an Existing Project"

    1b. Fill in the form:
        a. Project: SAFER
        b. Group Name: DISSENT
        c. the rest of the info... (careful with the phone number and username 
           because you need them to login and/or reset a password)

/------------------------/

2. Login in the platform

3. Access MedCo Experiment:
    In "Projects" tab:
        a. Select SAFER in the PID column
        b. Search for MedCo in "Experiments" tab
        c. Well just select it man!!!

4. Modify Experiment (select the machines):
    In the MedCo Experiment window select "Modify experiment":
        a. set server_count = number of servers
        b. set server_delay = network delay (e.g. 10ms)
        c. uncomment one of these tb-set-hardware $server($i) yyyyy 
           (yyyyy is the type of machines), e.g.: 
           tb-set-hardware $server($i) MicroCloud

    Note.
    You should check the availability of the machines 
    (# number of free machines of that type) in the MeCo Experiment 
    window under the "Experiment Options" menu

5. Setup servers:
    - In the MedCo Experiment window select "Swap In"
    - Wait until you get the Swap Success message

    Note.
    It takes a lot of time! And if it does not work keep trying 
    (sometimes it crashes suddenly).

6. Execute inside simul/ :
    ./simul -platform deterlab [-debug 1] runfiles/xxxxx.toml 
    (the first time it prompts for the creation of a deter.toml)
```

### ICCluster
```
1. Access iccluster website:
    http://install.iccluster.epfl.ch/Portal/

2. Request servers:
    Reservations/Spot Reservations -> Make a reservation
        a. select date
        b. select number of machines
        c. reserve

3. Setup servers:
    - MyServers/Setup tab
        a. add servers to setup list
        b. choose boot option: Ubuntu trusty amd64 installation via network
        c. select password (Customization): sMaukVI886x
        d. run setup

    - MyServers/List
        a. Actions -> Power -> Power Cycle (for each server)

4. Run servers:
    - Remove corresponding ssh keys from .ssh/know_hosts)

    - inside simul/ execute (the numbers are relative to the 
      number of each machine, e.g. iccluster029 -> 29):
        $GOPATH/src/gopkg.in/dedis/onet.v1/simul/platform
               /mininet/setup_iccluster.sh 29 30 31
    
    - Well! Now you just wait! :)

    - To watch what is happening do:
        watch "ps aux | tail"

    - To check if installation was successful:
        mn
        or comment line in setup_servers.sh and re-run setup_icccluster.sh: 
        #ssh -f $login "./install_mininet.sh &> /dev/null"

    - To see cores execution: htop

6. Clean mininet
    - for a in 29 30 31; do ssh root@iccluster0$a.iccluster.epfl.ch mn -c; done

5. Run simulation:
    - Execute inside simul/:
        ./simul -platform mininet [-debug 1] runfiles/xxxxx.toml

- Notes:
    -> To access each machine:
        ssh root@iccluster026.iccluster.epfl.ch

    -> You can check the log by accessing cat tmp/mininet.log
```

### Applications

Each application defines a set of APIs and deployment steps to install UnLynx in multiple conodes. This can either be done locally (for testing purposes) by simply executing `test.sh`  or in any set of machines, if they are able to communicate among each other.

```
1. Depending on the architecture of the linux servers being used execute:
    - ./compileLinux.sh (default is amd64)
 
2. Copy the executable and data files to each server
    - scp $GOPATH/github.com/JoaoAndre/Medco/app/default/medco [DEST]
    - scp $GOPATH/github.com/JoaoAndre/Medco/app/default/medco_test_data.txt [DEST]

Note. 
    To generate random data just have a look at: 
       github.com/JoaoAndreSa/MedCo/services/data/handle_data_test.go

3. For each server run a "server setup" and follow the installation guide
    - ./medco server setup

4. Create in your client machine (the one that will act as your client) 
   a group.toml and append the content of all the public.toml files 
   created during each setup.

5. Start each UnLynx conode
    - ./medco server -c private.toml

6. Run a query 
    - ./medco -d [debug-level] -f group.toml -s "{s0, s1}" 
        -w "{w0, 1, w1, 1}" -p "(v0 == v1 && v2 == v3)" -g "{g0, g1, g2}"

Note. 
    -s = select attributes
    -w = where attributes + values
    -p = query predicate
    -g = group by attributes


```