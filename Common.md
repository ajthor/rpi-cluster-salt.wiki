
- Install common development packages, including `git` and `python`.
- Install [Backblaze's B2 Cloud Storage](https://www.backblaze.com/b2/cloud-storage.html) cli on each node. This is a top-notch cloud storage service offered by a great company. Plus, you get 10GB free. We will use this for _rpiomega-backup_ when it is created.
- Install Docker on every machine, using the updated version, rather than the one provided by default.
- Update this script from the GitHub repository on the master node.
- Install Consul on the master and start it as a docker image.
- Install Docker Swarm on every machine in the cluster.
