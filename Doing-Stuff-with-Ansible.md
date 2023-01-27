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

## Using Ansible to setup SSH keys to use Ansible
Ansible wants to use SSH keys to create a connection to clients, so we are going to use Ansible to make the SSH keys to initiate a connection so we can use Ansible to manage the servers that we connected to. Yeah.

> [raspberries](https://github.com/ottter/raspberries)/[playbooks](https://github.com/ottter/raspberries/tree/main/playbooks)/setup-manager.yml
```yml
    - name: Check if SSH key '{{ssh_key_name}}' exists, or generate one
      openssh_keypair:
        path: "{{ lookup('env','HOME') + '/.ssh/{{ssh_key_name}}' }}"
        comment: "{{ssh_key_name}}"
        type: ed25519
        state: present
        force: no
      delegate_to: localhost
      run_once: yes
```
`ssh_key_name` is defined in `raspberries/playbooks/vars.yml` (for now) and is used to ✨*programmatically*✨ create and copy the correct key. I am using ed25519 instead of RSA because it is [better](https://goteleport.com/blog/comparing-ssh-keys/) and the compatibility issues aren't a problem for this purpose. Since this only has to (and should only should) run on `localhost`, I use `delegate_to` to assure that, along with `run_once`. An alternative would be to make the creation and the copying over of the SSH key a separate play using different `host` definitions. 

> [raspberries](https://github.com/ottter/raspberries)/[playbooks](https://github.com/ottter/raspberries/tree/main/playbooks)/setup-manager.yml
```yml
    - name: Copy SSH key to clients
      authorized_key:
        user: "{{ lookup('env', 'USER') }}"
        state: present
        key: "{{ lookup('file', lookup('env','HOME') + '/.ssh/{{ssh_key_name}}.pub') }}"
```
Does anyone know the best practice of using `lookup('env','HOME')` vs `~`? For this use case, atleast.