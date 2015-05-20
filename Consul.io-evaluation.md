Consul.io from [Hashicorp](https://www.hashicorp.com/)
---------------------

Consul.io is a part of a global project made by [hashicorp](https://www.hashicorp.com/). They want propose a complete solution for:

1. VAGRANT: a project for automatic provisioning of VM
2. PACKER: a project to pack vm from a cloud to another
3. SERF: a multi-provider network infrastructure
3. CONSUL: a project for service discovery, configuration and orchestration
4. TERRAFORM: provides a common configuration to launch infrastructure. It allows to run vms via a scripting language
5. VAULT: a project to maintain private ENV variables
6. ATLAS: a tool to manage a cloud infrastructure

Service discovery, configuration and orchestration made easy. Moreover, it includes a key-value storage the can be used to make a datacenter highly available, and aware. 

## Orchestration
Consul is able to control services that are already deployed. Has three features:

1- Event: can be used to deploy
```
$ consul event deploy 6DF7FE
```
2- Watch: can be used to execute scripts or there listening for an event, we can watch for everything that produces an event
```
$ consul watch -type event -name deploy /sur/bin/deploy.sh
```
3- Exec: to execute any shell command to all the datacenter

## Consul and Terraform + Docker
In order to make consul working on docker we can use:

- progrium/consul: to run consul as a service
- [registator](https://github.com/gliderlabs/registrator): that can used to register docker events for consul

But it is better to run outside the container. 

# Notes

1. [reference video](https://www.youtube.com/watch?v=zi89DZiWfqg)

