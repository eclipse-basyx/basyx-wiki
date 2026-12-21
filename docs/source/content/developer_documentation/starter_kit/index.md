# BaSyx Starter Kit

The [BaSyx Starter Kit](https://basyx.org) is a web application that generates a BaSyx setup. The user answers the questions of a wizard and downloads a ZIP file with a `docker-compose.yml`, the Web UI infrastructure configuration and the files the selected containers need. The generator runs in the browser. It starts no containers itself.

This section is for developers who want to extend the Starter Kit. To generate and start a setup, see the [Quick Start Guide](../../introduction/quickstart.md).

The source code is in [eclipse-basyx/basyx-starter-kit](https://github.com/eclipse-basyx/basyx-starter-kit). Its [README](https://github.com/eclipse-basyx/basyx-starter-kit#local-development) describes the local development setup and the tests. The [contributing guide](https://github.com/eclipse-basyx/basyx-starter-kit/blob/main/CONTRIBUTING.md) lists the checks a pull request has to pass.

## Table of Contents

* [Adding Third-Party Services](third_party_services.md)

```{toctree}
:hidden:
:maxdepth: 1

third_party_services
```
