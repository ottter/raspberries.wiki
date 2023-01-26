Servers still need to be set up before Kubernetes gets running, so (for now) I only plan to get the basics up and running before I let K3s take over. I may want to check in on the servers individually, or automate some other processes that Ansible just does better than Kubernetes. [This is a good article](https://www.ansible.com/blog/how-useful-is-ansible-in-a-cloud-native-kubernetes-environment) that helps explain how Ansible is still critical in a Kubernetes environment for Container Builds, Cluster Management, and Application Lifecycles.

## Goals with Ansible
Right now this is what I have planned, and this might change down the line so this page might not cover it all

- Update the servers with the most recent patches
- Install QoL and useful packages that don't come with basic OS install (I need `tree`, man)
- Avoid DNS by using `/etc/hosts`
- Automate the setup steps outlined pages ago (SSH keys, installing stuff, etc)


## Running on both localhost and remote clients
By default, Ansible assumes you're using SSH to connect to client machines. Running Ansible on the local machine doesn't like that so I have to change the connection type. Easy.
`./inventory.yml`
```yaml
---
all:
  hosts:
    localhost:
      ansible_connection: local
```
