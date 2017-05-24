# Layout

UnLynx is divided in different folders that organize source code by categories. UnLynx has two different modes of execution: default and i2b2.  

### Folder structure

    .
    ├── app                  # App files to allow the deployment of UnLynx
        ├── default                 
    ├── lib                  # Tools and utilities for protocols, services and apps
        ├──  i2b2
        ├──  /*/
    ├── protocols            # Contains all the building blocks
    ├── services             # Contains services (aggregation of building blocks)
        ├──  default
        ├──  i2b2
    ├── simul                # Code for simulating UnLynx in different environments
        ├──  platform        # Simulation guidelines for different platforms
        ├──  runfiles        # .toml files that allow setting up different simulations
        ├──  test_data       # Files with runtime data (.csv)
    ├── LICENSE
    └── README.md

> Check each of our services (`github.com/JoaoAndreSa/Medco/services/default` and `github.com/JoaoAndreSa/Medco/services/i2b2`) for more details.

### Default

The default version of UnLynx was built with the intention of supporting the sharing of sensitive data in a secure and private way. Our solution starts with a query sent to UnLynx and then broadcast to a number of different data providers. Each of these will respond with homomorphically encrypted data. This information will be encrypted under a collective key (collectively built by the conodes) and then shuffled, thus, preventing any entity from linking back the responses to their respective owners. UnLynx will deterministically compute tags on some of the response fields and then use them to aggregate the remaining sensitive data. The final results are sent back to the querier.

### I2B2

The I2B2 version of UnLynx is specifically built to allow the same number of operations for a future [I2B2](https://www.i2b2.org/) environment. It is different from the default version in the sense that each data provider will send and deterministically tag their data "independently" from one another. These intermediate results are only then shared and shuffled and the final response is broadcast to each of the data providers. 