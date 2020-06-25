# Motivation
GoShimmer is shipped with its internal node dashboard that you can reach at `127.0.0.1:8081` by default. While this dashboard provides some basic metrics information, its main functionality is to provide a graphical interface to interact with your node.

Node operators who wish to have more insights into what is happening within their node have the option to enable a [Prometheus](https://prometheus.io/) exporter plugin that gathers important metrics about their node. To visualize these metrics, a [Grafana Dashboard](https://grafana.com/oss/grafana/) is utilized.

# Setting up
Depending on how you run your GoShimmer node, there are different ways to set up the **Monitoring Dashboard**.
## Docker
One of the easiest ways to run a node is to use [Docker](https://www.docker.com/). To automatically launch GoShimmer and the Monitoring Dashboard with docker, follow these steps:
1. [Install docker](https://docs.docker.com/get-docker/). On Linux, make sure you install both the [Docker Engine] 
   (https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/).
2. Clone the GoShimmer repository.
   ```bash
   $ git clone git@github.com:iotaledger/goshimmer.git
   ```
3. Create a `config.json` from the provided `config.default.json`.
   ```bash
   $ cd goshimmer
   $ cp config.default.json config.json
   ```
   Make sure, that following entry is present in `config.json`:
   ```json
     "prometheus": {
       "bindAddress": "127.0.0.1:9311"
     },
   ```
4. From the root of the repo, start GoShimmer with:
   ```bash
   $ docker-compose up
   ```

You should be able to reach the Monitoring Dashboard via browser at `localhost:3000`. Default login credentials are:
* `username` : admin
* `password` : admin

After initial login, you will be prompted to change your password.
You can experiment with the dashboard, change layout, add panels and discover metrics. Your changes will be saved into a Grafana database located in the repo at `tools/monitoring/grafana/grafana.db`.
## Binary