[Docker Swarm](http://docs.docker.com/swarm/)
----------

Swarm serves the standard Docker API, so any tool which already communicates with a Docker daemon can use Swarm to transparently scale to multiple hosts: Dokku, Compose, Krane, Deis, DockerUI, Shipyard, Drone, Jenkins... and, of course, the Docker client itself.

The goal of Swarm is to provide a smooth out-of-box experience for simple use cases, and allow swapping in more powerful backends, like Mesos, for large scale production deployments.


# Installation

The installation is simple and well explained in the [doc](http://docs.docker.com/swarm/).
It is interesting that when you deploy a container it will be deployed in the cluster and can scale in it. 
We setup a node composed of 3 members. The only problem is related to security. Probably we will need to bind the service on a VPN and to open only some ports for the public services.


Here an example of cluster configuration
```
dtk@dtk-1:~$ docker -H tcp://10.173.34.104:2375 info
Containers: 6
Strategy: spread
Filters: affinity, health, constraint, port, dependency
Nodes: 3
 dtk-1: 10.173.34.104:4243
  └ Containers: 2
  └ Reserved CPUs: 0 / 2
  └ Reserved Memory: 0 B / 7.148 GiB
 dtk-2: 10.173.14.75:4243
  └ Containers: 2
  └ Reserved CPUs: 0 / 2
  └ Reserved Memory: 0 B / 7.148 GiB
 dtk-3: 10.173.34.108:4243
  └ Containers: 2
  └ Reserved CPUs: 0 / 2
  └ Reserved Memory: 0 B / 7.148 GiB
```

More Details are available at the private repo of the team.

