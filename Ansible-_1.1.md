*Referense : https://docs.ansible.com/ansible/2.9/installation_guide/intro_installation.html*

### Prerequisite

- Control node: the host on which you use Ansible to execute tasks on the managed nodes
- Managed node: a host that is configured by the control node

- [x] ssh is established.

IP address 192.0.2.10 is an example in this case.

```
ssh -l ubuntu 192.0.2.10
```

```
The authenticity of host '192.0.2.10 (192.0.2.10)' can't be established.
ECDSA key fingerprint is SHA256:MZfk....vUtw.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
```


### Install Ansible on Ubuntu

```
sudo apt update
sudo apt -y install software-properties-common
```

The following questions regarding geolocation and time zone will appear during installation.

```
Please select the geographic area in which you live. Subsequent configuration questions will narrow this down by presenting a list of cities, representing the time zones in which they are located.

  1. Africa  2. America  3. Antarctica  ...  13. Etc
Geographic area:　6  (<-Asia)

Please select the city or region corresponding to your time zone.

  1. Aden  2. Almaty  3.Aman  ...  84. Ust-Nera
Time zone: 35  (<-Jakarta)
```

```
sudo apt-add-repository --yes --update ppa:ansible/ansible
sudo apt -y install ansible
```

```
ansible --version
```

```
ansible [core 2.12.10]
  config file = /etc/ansible/ansible.cfg
  configured module search path = ['/root/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /usr/lib/python3/dist-packages/ansible
  ansible collection location = /root/.ansible/collections:/usr/share/ansible/collections
  executable location = /usr/bin/ansible
  python version = 3.8.10 (default, Jun 22 2022, 20:18:18) [GCC 9.4.0]
  jinja version = 2.10.1
  libyaml = True
```

Edit `/etc/ansible/hosts`.

```
sudo nano /etc/ansible/hosts
```

Add the following line
```
[sensor]
192.0.2.10
```

```
ansible all --list-hosts
```

```
  hosts (1):
    192.0.2.10
```

```
ansible all -u ubuntu -m ping
```

```
192.0.2.10 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

```
ansible-playbook -i inventory.yml playbook.yml
```

```
all:
  hosts:
    18.183.209.80:
  children:
    ntpservers:
      hosts:
        18.183.209.80:
      vars:
        ansible_ssh_user: ubuntu
```
```
- hosts: ntpservers
  become: true
  tasks:
  - name: Set timezone to Asia/Tokyo
    timezone:
      name: Asia/Tokyo
      hwclock: UTC
```
