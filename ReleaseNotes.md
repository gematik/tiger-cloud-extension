# Changelog tiger-cloud-extension

# Release 5.0.0
## Breaking Changes
* TGR-2351: Migrate tiger to JDK 21
* TCLE-46: update pom for Jandex

# Release 4.4.4

* TCLE-43: Fixed DockerManager initialization so Docker is only required when a docker or compose server is configured.
* TGR-2227: Make the DockerServer type use the DNS injected by Canopy.

# Release 4.1.18

* TCLE-37: Fixed a deadlock condition happening when a testsuite starts multiple docker or compose servers in parallel.

# Release 4.1.17

## Features

* TGR-2039: Log-Output of docker containers can now be switched off.

## Bugfixes

* TGR-2039: Fixed clashing port-mappings when starting docker containers with exposed ports.

# Release 4.1.15

# BREAKING CHANGE

* TGR-2012: dockerOptions.proxied is now by default false. If you want to proxy the docker container via tiger-proxy, you have to set it to true explicitly.

## Features

* TGR-2012: dockerOptions.networkMode: Allows to set the network mode of the docker container. This can be any of bridge, host, none, container or custom.
You can now also set networkName to either the container to be attached to (if mode is container) or the name of a custom network (if mode is custom). This second setting is especially useful when using docker compose networks.


## Bugfixes

* TGR-2012: Error-Message when starting docker container with non-existing files (copyFiles).

# Release 4.1.14

# BREAKING CHANGE

* Port-Mappings are now done explicitly. This supersedes the behavior up to now. Docker-Containers can now expose multiple ports directly to defined host ports.

```yaml
servers:
  tigerProxyAsDocker:
    source:
      - gematik1/tiger-proxy-image
    version: 4.1.1
    type: docker
    dockerOptions:
      ports:
        - "80:8080"
        - "${free.port.1}:9090"
```

## Features

* TESTHUB-1: Add server-name to log-output for docker containers.
* TCLE-35 - upgrade to tiger 4.1.0, testcontainers 2.0.2
* TESTHUB-1: Extra-hostnames can now be added to docker containers:

```yaml
servers:
  tigerProxyAsDocker:
    source:
      - gematik1/tiger-proxy-image
    version: 4.1.1
    type: docker
    dockerOptions:
      extraHosts:
        - blubServer:host-gateway
```

# Release 4.0.9
* TCLE-34 - update tiger in pom
* TCLE-32 - checks for CI pipeline added

# Release 3.7.6

## Features

* upgrade to tiger 3.7.6


# Release 10.0.19

## Features

* upgrade to
  * testcontainers 1.20.6
  * tiger 3.7.0

# Release 10.0.18

## Features

* upgrade to 
  * testcontainers 1.20.4
  * tiger 3.6.1
  * junit 5.11.4

## Bugfixes
* TCLE-17 - a rootCA is not necessarily present at Tiger Proxy keystore
* TGR-1660: Jenkins notification for release pipeline adjusted

# Release 1.0.11

## Features

* upgrade to testcontainers 1.20.1

# Release 1.0.10

* starting a server of type `docker` with a local image no longer tries to retrieve the image from a remote registry.
* with the server type `docker` it is now possible to copy files into the container via the configuration.
* upgrade to Tiger 3.1.2
* the server type `compose` now adds routes to the tiger proxy for every mapped port. The routes are in the format:
  `http://<serverName>-<composeServiceName>-<exposedDockerPortNumber> -> http://localhost:<hostPortNumber>`

# Release 1.0.9

## Features

* upgrade to upcoming Tiger 3.0.0 release
* upgrade spring boot 3.2.1
* upgrade to testcontainers 1.19.3

# Release 1.0.6

## Features

* upgrade to Tiger 2.3.2

# Release 1.0.4

## Features

* upgrade to Tiger 2.2.1

# Release 1.0.3

## Features

* upgrade to java 17 and Tiger 2.0.0
