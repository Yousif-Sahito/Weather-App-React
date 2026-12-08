# Weather App React

React-based weather application scaffold with Leaflet map dependencies. The repository root contains a package manifest and a `weather` Git submodule reference.

## Current repository state

The checked-in root `package.json` declares React, Leaflet, and React Leaflet, but does not define start, development, or build scripts. The `weather` directory is a submodule reference; the repository currently has no `.gitmodules` configuration to resolve its remote automatically.

To make a fresh clone reproducible, restore the submodule URL and initialization instructions, then document the app's actual scripts and environment requirements. Until then, this repository is not a self-contained runnable application.

## Technology

- React
- Leaflet and React Leaflet

No runtime behavior, weather provider, API key, or deployment is claimed by this scaffold README.
