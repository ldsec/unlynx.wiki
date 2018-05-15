# Layout

UnLynx is divided in different folders that organize source code by categories.

### Folder structure

    .
    ├── app                  # App files to allow the deployment of UnLynx
    ├── lib                  # Tools and utilities for protocols, services and apps
        ├──  proofs          # Proofs building and verifying tools
        ├──  store
    ├── protocols            # Contains all the building blocks
        ├──  utils
    ├── services             # Contains services (aggregation of building blocks)
        ├──  api.go          # Client-side
        ├──  service.go      # Server-side
    ├── simul                # Code for simulating UnLynx in different environments
        ├──  platform        # Simulation guidelines for different platforms
        ├──  runfiles        # .toml files that allow setting up different simulations
        ├──  test_data       # Files with runtime data (.csv)
    ├── LICENSE
    └── README.md

