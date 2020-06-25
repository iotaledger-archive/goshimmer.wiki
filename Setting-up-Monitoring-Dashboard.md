# Motivation
GoShimmer is shipped with its internal node dashboard that you can reach at `127.0.0.1:8081` by default. While this dashboard provides some basic metrics information, its main functionality is to provide a graphical interface to interact with your node.

Node operators who wish to have more insights into what is happening within their node have the option to enable a [Prometheus](https://prometheus.io/) exporter plugin that gathers important metrics about their node. To visualize these metrics, a [Grafana Dashboard](https://grafana.com/oss/grafana/) is utilized.

# Setting up
Depending on how you run your GoShimmer node, there are different ways to set up the **Monitoring Dashboard**.
## Docker
One of the easiest ways to run a node is to use [Docker](https://www.docker.com/). To automatically launch GoShimmer and the Monitoring Dashboard with docker, follow these steps:
1. [Install docker](https://docs.docker.com/get-docker/). On Linux, make sure you install both the [Docker Engine](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/).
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

You should be able to reach the Monitoring Dashboard via browser at [localhost:3000](http://localhost:3000). Default login credentials are:
* `username` : admin
* `password` : admin

After initial login, you will be prompted to change your password.
You can experiment with the dashboard, change layout, add panels and discover metrics. Your changes will be saved into a Grafana database located in the repo at `tools/monitoring/grafana/grafana.db`.

## Binary
If you run the [released binaries](https://github.com/iotaledger/goshimmer/releases), or build GoShimmer from source, you need to setup Prometheus and Grafana separately, furthermore, you have to configure GoShimmer to export data.

### Goshimmer Configuration
1. Make sure that the `prometheus.bindAddress` config parameter is set in your `config.json`:
   ```json
     "prometheus": {
       "bindAddress": "127.0.0.1:9311"
     },
   ```
2. Make sure, that the `prometheus` plugin is enabled in your `config.json`:
   ```json
   "node": {
     "disablePlugins": [],
     "enablePlugins": ["prometheus"]
   },
   ```
### Install and Configure Prometheus
1. [Download](https://prometheus.io/download/) the latest release of Prometheus for your system.
2. Unpack the downloaded file:
   ```bash
   $ tar xvfz prometheus-*.tar.gz
   $ cd prometheus-*
   ```
3. Create a `prometheus.yml` in the unpacked directory with the following content:
   ```yaml
   scrape_configs:
       - job_name: goshimmer_local
         scrape_interval: 5s
         static_configs:
         - targets:
           # goshimmer prometheus plugin export
           - 127.0.0.1:9311
   ```
4. Start Prometheus from the unpacked folder:
   ```bash
   # By default, Prometheus stores its database in ./data (flag --storage.tsdb.path).
   $ ./prometheus --config.file=prometheus.yml
   ```
5. You can access the prometheus server at [localhost:9090](http://localhost:9090).
6. (Optional) Prometheus server is running, but observe that [localhost:9090/targets](http://localhost:9090/targets) shows the target being `DOWN`. Run GoShimmer with the configuration from the previous stage, and you will soon see the `goshimmer_local` target being `UP`.

Prometheus now collects metrics from your node, but we need to setup Grafana to visualize the collected data.

### Install and configure Grafana
Head over to [Grafana Documentation](https://grafana.com/docs/grafana/latest/installation/) and install Grafana. For Linux, the OSS Release is recommended.

#### Linux
Depending on where you install Grafana from, the configuration directories will change. For clarity, we will proceed with the binary install here.
1. [Download Grafana](https://grafana.com/grafana/download) binary and extract it into a folder.
   For example:
   ```bash
   $ wget https://dl.grafana.com/oss/release/grafana-7.0.4.linux-amd64.tar.gz
   $ tar -zxvf grafana-7.0.4.linux-amd64.tar.gz
   ```
2. We will need couple files from the GoShimmer repository. Here we suppose, that you have the repository directory `goshimmer` on the same level as the extracted `grafana-7.0.4` directory:
```
├── grafana-7.0.4   
│   ├── bin       
│   ├── conf         
│   ├── LICENSE   
│   ├── NOTICE.md
│   ├── plugins-bundled
│   ├── public 
│   ├── README.md
│   ├── scripts 
│   └── VERSIO
├── goshimmer               
│   ├── CHANGELOG.md
│   ├── client             
│   ├── config.default.json
    ...
```
   We copy a couple configuration files from the repository into Grafana's directory:
   ```
   $ cp -R goshimmer/tools/monitoring/grafana/dashboards grafana-7.0.4/conf (TODO: figure out how to mount dashboards dir !!!)
   $ cp goshimmer/tools/monitoring/grafana/provisioning/datasources/datasources.yaml grafana-7.0.4/conf/provisioning/datasources/datasources.yaml
   $ cp goshimmer/tools/monitoring/grafana/provisioning/dashboards/dashboards.yaml grafana-7.0.4/conf/provisioning/dashboards/dashboards.yaml
   ```

3. Run Grafana.
   ```
   $ cd grafana-7.0.4/bin
   $ ./grafana-server
   ```
4. Open Moitoring Dashboard at [localhost:3000](http://localhost:3000)


#### Grafana Config with any OS (via GUI)