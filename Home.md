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
James@Desktop:~$ apt update
James@Desktop:~$ apt upgrade 
James@Desktop:~$ python3 -m pip -V  # Check if pip is installed
```

If pip is not installed, then install it:
```console
James@Desktop:~$ curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
James@Desktop:~$ python3 get-pip.py --user
```

If PATH warnings are getting annoying (added PATH may vary):
```console
James@Desktop:~$ export PATH="$HOME/.local/bin:$PATH"
```

## Configuring SSH for Ansible
Before doing anything with Ansible, I would like my SSH keys setup to make any connections between servers easier. Each server, including my WSL control node should have an `ansible` account that has sudo access.

```console
james@hades:~$ sudo adduser ansible
james@hades:~$ sudo usermod -aG sudo ansible
```

```console
James@Desktop:~$ sudo adduser ansible
James@Desktop:~$ sudo usermod -aG sudo ansible
James@Desktop:~$ su ansible
ansible@Desktop:~$ ssh-keygen 
   # can just hit enter through the messages
ansible@Desktop:~$ ssh-copy-id ansible@hades  
   # -i flag will have to be used if not using the default location ~/.ssh/id_rsa
   # test by following the login prompt and connecting to the server
ansible@Desktop:~$ ssh-copy-id ansible@persephone
ansible@Desktop:~$ exit
```
### Quick authentication on each server

A good one-liner to use for something like this is to first have a `hosts.txt` file that has the IPs (or the aliases such as in `/etc/hosts` in my environment) separated by a new line, and then run the below command on the *control node*:

```console
ansible@Desktop:~$ ssh-keygen && for host in $(cat hosts.txt); do ssh-copy-id $host; done
```

By this point it should be possible to SSH from the ansible user on WSL to the ansible users created on each Pi server without a password.

## First Ansible Playbook

Before trying to do anything complex, you want to make sure that everything is working properly. This can be cleaned up or removed after.

~/inventory.yaml
```yaml
all:
  hosts:
    underworld:
    hades:
    persephone:
```

~/hello-world.yml
```yaml
- name: Hello World
  hosts: all
  connection: local

  tasks:
  - name: debug
    debug:
      msg: Hello, World!
```
Note that the command should be ran as the `ansible` user on the designated control node or else it will not work.
```console
ansible@Desktop:~$ ansible-playbook -i inventory.yaml hello-world.yaml
```
It should look something like this and then you're good to continue
![Hello World](https://github.com/ottter/raspberries/blob/main/wiki/images/ansible_helloworld.png)
