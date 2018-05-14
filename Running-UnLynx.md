# Running UnLynx

UnLynx can be split in different running instances. The _**protocols**_ specify individual elements/building blocks that compose our software tool and can be tested independently. The _**services**_ are the assembly of the different protocols into something that can provide different functionalities. The _**simulations**_ enable the simulation of each of our services or protocols under specific settings. Finally, the _**applications**_ use a real deployment of UnLynx to design a set of APIs than can be made available to potential users. There are 4 global parameters in `github.com/lca1/unlynx/lib/constants.go` that can be set before executing any of these instances.

* `TIME`           - `TIME` is true if we want to measure the time of computations.
* `PARALLELIZE`    - `PARALLELIZE` is true if we want to use multi-threading for computations.
* `VPARALLELIZE`   - `VPARALLELIZE` allows to choose the level of parallelization in the vector computations (>=1).
* `DIFFPRI`        - `DIFFPRI` enables the DRO protocol (Distributed Results Obfuscation).

## Protocols

As told above, the protocols permit to modify encrypted data and enable a full query for the services describe below.

Below the encrypted elements are called `ciphertexts`

For each different protocol a test is created (mostly for unit testing) that offers a small overview on how each block operates and ensures that the code executes as expected. Each instance can be directly run either by using an IDE ([IntelliJ IDEA](https://www.jetbrains.com/idea/)) or executing `go test`.

### Add/remove a server
`addrm_server_protocol.go` allows to remove/add a server contribution to the encryption of ciphertexts.
Unlynx permits to add more servers to the collective aggregation. This protocol permit to do this reencryption.
It takes as parameters:
 * `onet.TreeNodeInstance`: Servers of the collective authority
 * `TargetOfTransformation []CipherText`: the list of elements to adapt
 * `KeyToRm kyber.Scalar`: the added / removed server private key
 * `Add bool`: Set to true to add, false to remove the server
 * `Proofs bool`: Set to true in order to calculate proofs of the protocol operations and publish them.

The protocol return the result in the channel `FeedbackChannel` (of the form `[]CipherText`)

### Collective aggregation
The collective aggregation protocol permits the cothority to collectively aggregate the local results of a query of all the servers.
It uses the tree structure of the cothority.  The root sends down an aggregation trigger message. The leafs respond with their local result and other nodes aggregate what they receive before forwarding the aggregation result up the tree until the root can produce the final result.

It takes as parameters:
 * `GroupedData map[GroupingKey]FilteredResponse`: Data to regroup
 * `SimpleData []CipherText`: Data to regroup (simpler format)
 * `Proofs bool`: Set to true in order to calculate proofs of the protocol operations and publish them.

You can note that there is to possible input for the data to aggregate. When running the protocol, put your data as of the two parameters, but not both (otherwise the protocol will throw an error).

The protocol return the result in the channel `FeedbackChannel` (in the form of `map[GroupingKey]FilteredResponse`)

### Deterministic tagging
The distributed deterministic tagging protocol permits to add a deterministic tag to ciphertexts
The El-Gamal encrypted elements should be encrypted by the collective public key of the cothority.
In that case, each cothority server (node) can remove his secret contribution and homomorphically multiply the ciphertext to participate in the tag creation.
This is done by creating a circuit between the servers. The data is sent through this circuit and each server applies its transformation on it and forwards it to the next node in the circuit until it comes back to the server who started the protocol.

It takes as parameters:
 * `TargetOfSwitch []CipherText`: data from which to calculate and extract the tags.
 * `Proofs bool`: Set to true in order to calculate proofs of the protocol operations and publish them.

The protocol return the result in the channel `FeedbackChannel` (in the form of `[]DeterministCipherText`)

### Key switching
The key switching protocol permits to switch a ciphertext encrypted under a specific key by using an El-Gamal encryption (probabilistic) to a ciphertext encrypted under another key.
The ciphertexts should be encrypted by the collective public key of the cothority.
In that case, each cothority server (node) can remove his El-Gamal secret contribution and add a new secret contribution containing the new key. By doing that the ciphertext is never decrypted.
This is done by creating a circuit between the servers. The data is sent through this circuit and each server applies its transformation on the ciphertext and forwards it to the next node in the circuit until it comes back to the server who started the protocol.

It takes as parameters:
 * `TargetOfSwitch []CipherText`: The data on to perform the keyswitch
 * `TargetPublicKey kyber.Point`: The public key of the querier
 * `Proofs bool`: Set to true in order to calculate proofs of the protocol operations and publish them.

The protocol return the result in the channel `FeedbackChannel` (in the form of `[]CipherText`)

### Shuffling
The shuffling protocol permits to rerandomize and shuffle a list of ciphertexts.
The given data should be encrypted by the collective public key of the cothority.
In that case, each cothority server (node) can homomorphically rerandomize and shuffle the ciphertexts. This is done by creating a circuit between the servers.
The data is sent through this circuit and each server applies its transformation on it and forwards it to the next node in the circuit until it comes back to the server who started the protocol.

It takes as parameters:
 * `TargetOfShuffle [][]CipherText`: The data that need to be shuffle
 * `Proofs bool`: Set to true in order to calculate proofs of the protocol operations and publish them.

The protocol return the result in the channel `FeedbackChannel` (in the form of `[][]CipherText`)

## Services

The default service work as described in this image :
![Unlynx default service flow](https://s31.postimg.cc/5n7sz32bv/Unlynx_service.png)

The default service starts with a querier who wants to retrieve some aggregate information about sensitive data stored by multiple data providers (DPs). The query is sent to a chosen server that broadcasts it to the other servers in the collective authority (CA). Then, the servers broadcast the request to all DPs that respond with the requested  data in encrypted form. These data are securely and privately processed by the servers (throught the differents protocol describe above), before the query result is sent to the querier, who is then able decrypt the final result.

Similarly to the protocols, our service (call default) comes with a set of test functions that offer the possibility to run this secure sharing tool under specific testing scenarios. These can be carried out either by using and IDE or executing `go test`.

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

