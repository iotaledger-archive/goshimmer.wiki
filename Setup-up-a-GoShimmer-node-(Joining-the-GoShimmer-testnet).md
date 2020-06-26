This page describes how to setup your own GoShimmer node in the Goshimmer testnet with Docker.

> **DISCLAIMER: Note that there will be breaking changes frequently (approx. bi-weekly) where the entire network needs to upgrade. If you don't have time to continously monitor and upgrade your node, then running a GoShimmer node might not be for you.** We want to emphasize that running a GoShimmer node requires proper knowledge in Linux and IT related topics such as networking and so on. It is not meant as a node to be run by people with little experience in the mentioned fields.

Running a node in the GoShimmer testnet node helps us in the following ways:
* It increases the amount of nodes in the network and thus lets it form a more realistic network.
* Your node will be configured to send debug log messages to a centralized logger from which we can assess and debug research questions and occurring problems.
* Your node is configured to send metric data to a centralized analysis server where we store information such as resource consumption, traffic, FPC vote context processing and so on. This data helps us further fostering the development of GoShimmer and assessing network behavior.
* If you expose your HTTP API port, you provide an entrypoint for other people to interact with the network.

# Hardware Requirements

> **Note that we do not provide a Docker image or binaries for ARM based systems such as Raspberry Pis.**

We recommend running GoShimmer on a x86 VPS with following minimum hardware specs:
* 2 cores / 4 threads
* 4 GB of memory
* 50 GB of disk space

A cheap [CX21 Hetzner instance](https://www.hetzner.de/cloud) is thereby sufficient.

If you plan on running your GoShimmer node from home, please only do so if you know how to properly configure your NAT, as otherwise your nodes doesn't fully participate in the network.

# Install