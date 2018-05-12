# Layout

UnLynx is divided in different folders that organize source code by categories. UnLynx has two different modes of execution: default and i2b2.  

### Folder structure

    .
    ├── app                  # App files to allow the deployment of UnLynx
    ├── lib                  # Tools and utilities for protocols, services and apps
        ├──  proofs          # Proofs building and verifying tools
        ├──  store
    ├── protocols            # Contains all the building blocks
        ├──  utils
    ├── services             # Contains services (aggregation of building blocks)
        ├──  default
    ├── simul                # Code for simulating UnLynx in different environments
        ├──  platform        # Simulation guidelines for different platforms
        ├──  runfiles        # .toml files that allow setting up different simulations
        ├──  test_data       # Files with runtime data (.csv)
    ├── LICENSE
    └── README.md

Check the service (`github.com/lca1/unlynx/services/default`) for more details.

### Default

The default version of UnLynx was built with the intention of supporting the sharing of sensitive data in a secure and private way. Our solution starts with a query sent to UnLynx and then broadcast to a number of different data providers. Each of these will respond with homomorphically encrypted data. This information will be encrypted under a collective key (collectively built by the conodes) and then shuffled, thus, preventing any entity from linking back the responses to their respective owners. UnLynx will deterministically compute tags on some of the response fields and then use them to aggregate the remaining sensitive data. The final results are sent back to the querier.