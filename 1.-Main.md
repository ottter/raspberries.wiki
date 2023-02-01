## Prerequisites

- Basic Linux Knowledge
- 1 or more Raspberry Pis
- Time
- Static IP reservations each server being used (optional)

## Initial (Headless) Pi Setup

There are plenty of guides on how to do this laying around so I will just link to a couple of them. The goal by the end of this should be to have a Pi that can connect to WiFi, access to a local admin account, and optionally custom hostname.

- [Headless Raspberry Pi Setup](https://pimylifeup.com/headless-raspberry-pi-setup/)
- [How to setup your Raspberry Pi, Headless!](https://www.hackster.io/435738/how-to-setup-your-raspberry-pi-headless-8a905f)
- [How to Set Up a Headless Raspberry Pi, Without Ever Attaching a Monitor](https://www.tomshardware.com/reviews/raspberry-pi-headless-setup-how-to,6028.html)

### Note about Static IP moving forward

I just use my router settings to create static local IP reservations for each server so that I can use custom hostnames to make everything easier. My `/etc/hosts` file looks something like what is below. Yes, I could use Active Directory. No, I don't want to.
```
192.168.0.200   Desktop homebase underworld
192.168.0.201   hades
192.168.0.202   persephone kore cora
192.168.0.203   nyx
192.168.0.204   charon
```

## WSL as a Control Node

Since I will be using Ansible to help configure all of the servers, I chose to use a Control Node to make it a bit easier. I will be using my personal Windows computer with WSL. Below has all the information one needs to learn about and set up their own WSL environment.

 - [What is the Windows Subsystem for Linux?](https://learn.microsoft.com/en-us/windows/wsl/about)

Since a lot of this part is in guides everywhere I hope future me who forgets the basics knows where to look, so I'll just be giving a major overview of what has to be done.

```console
james@Desktop:~$ apt update
james@Desktop:~$ apt upgrade
james@Desktop:~$ python3 -m pip -V  
    # Check if pip is installed

If pip is not installed, run these commands:
```console
james@Desktop:~$ curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
james@Desktop:~$ python3 get-pip.py --user
```

If PATH warnings are getting annoying (PATH being added may vary):
```console
james@Desktop:~$ export PATH="$HOME/.local/bin:$PATH"
```

```console
james@Desktop:~$ sudo apt install ansible --yes
```

## Configuring SSH for Ansible
Before doing anything with Ansible, I would like my SSH keys setup to make any connections between servers easier and without having to enter a password each time.

```console
james@Desktop:~$ ssh-keygen -t ed25519 -C "james"
james@Desktop:~$ ssh-keygen -t ed25519 -C "ansible"
   # the 'james' key is for myself and 'ansible' will only be used by ran playbooks
   # change the default filename to something unique. I just did "ansible" for the ansible key
james@Desktop:~$ ssh-copy-id -i ~/.ssh/ansible.pub hades
   # then do this on each server in the cluster
```
### Quick authentication on each server

A good one-liner to use for something like this if going through more than a couple of servers. First, make a `hosts.txt` file that has the IPs (or the aliases such as in `/etc/hosts` in my environment) separated by a new line, and then run the below command on the *control node*:

```console
james@Desktop:~$ keyfile=~/.ssh/ansible
james@Desktop:~$ ssh-keygen -t ed25519 -f $keyfile -C "ansible" && for host in $(cat hosts.txt); do ssh-copy-id -i $keyfile+.pub $host; done
```

By this point it should be possible to SSH from the ansible user on WSL to the ansible users created on each Pi server without a password.

## First Ansible Playbook

Before trying to do anything complex, you want to make sure that everything is working properly. This can be cleaned up or removed after.

~/raspberries/ansible.cfg
```
[defaults]
PRIVATE_KEY_FILE= ~/.ssh/ansible
INVENTORY = ./inventory.yml
```

~/raspberries/inventory.yaml
```yaml
all:
  hosts:
    underworld:
    hades:
    persephone:
```

~/raspberries/playbooks/hello-world.yml
```yaml
- name: Hello World
  hosts: all
  connection: local

  tasks:
  - name: debug
    debug:
      msg: Hello, World!
```

Because of the information in `ansible.cfg`:
- Inventory does not have to be specified
- The playbook will use the `ansible` SSH created before to reach the other servers

```console
james@Desktop:~/raspberries$ ansible-playbook playbooks/hello-world.yaml
```
It should look something like this and then you're good to continue
![Hello World](https://github.com/ottter/raspberries/blob/main/wiki/images/ansible_helloworld.png)
