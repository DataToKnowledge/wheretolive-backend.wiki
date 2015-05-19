Mesosphere Setup
--------

# base Cluster

## Master

- account: sub1
- vm name: master-1
- Location: West Europe
- Capabilities: 2 core 7gb ram 100gb ssd
- zookeeper id: 1

## Slave 1

- account: sub2
- vm name: slave-1
- Location: West Europe
- Capabilities: 2 core 7gb ram 100gb ssd

## Slave 2

- account: sub0
- vm name: slave-2
- Location: West Europe
- Capabilities: 2 core 7gb ram 100gb ssd


## Summary

I have installed Mesosphere, Marathon, Chronos, docker and google kubernets. The installation is simple but tedious. Of course we will investigate Chef or Ansible to make it faster.

What is interesting is that with Mesos, Marathon and Chronos we can scale our backend service that go to the database.
With Kubernetes we can create our frontend. However we will investigate other orchestration services. I found kubernetes a tedious to setup especially for containers in contrast to DOKKU.

#Notes

1. [Tutorial on how to install mesosphere](https://www.digitalocean.com/community/tutorials/how-to-configure-a-production-ready-mesosphere-cluster-on-ubuntu-14-04)
2. [Tutorial exercises on Mesosphere](http://docs.mesosphere.com/intro-course/intro.html)
