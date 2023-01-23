Welcome to the raspberries wiki!

## Prerequisites

- Basic Linux Knowledge
- 1 or more Raspberry Pis
- Time

## Initial (Headless) Pi Setup

There are plenty of guides on how to do this laying around so I will just link to a couple of them. The goal by the end of this should be to have a Pi that can connect to WiFi, access to a local admin account, and optionally custom hostname.

- [Headless Raspberry Pi Setup](https://pimylifeup.com/headless-raspberry-pi-setup/)
- [How to setup your Raspberry Pi, Headless!](https://www.hackster.io/435738/how-to-setup-your-raspberry-pi-headless-8a905f)
- [How to Set Up a Headless Raspberry Pi, Without Ever Attaching a Monitor](https://www.tomshardware.com/reviews/raspberry-pi-headless-setup-how-to,6028.html)


## WSL as a Control Node

Since I will be using Ansible to help configure all of the servers, I chose to use a Control Node to make it a bit easier. I will be using my personal Windows computer with WSL. Below has all the information one needs to learn about and set up their own WSL environment.

 - [What is the Windows Subsystem for Linux?](https://learn.microsoft.com/en-us/windows/wsl/about)

Since a lot of this part is in guides everywhere I hope future me who forgets the basics knows where to look, so I'll just be giving a major overview of what has to be done.

```console
James@Desktop:~$ apt upgrade 
James@Desktop:~$ apt update 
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