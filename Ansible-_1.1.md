Please refer the following url.

https://docs.ansible.com/ansible/2.9/installation_guide/intro_installation.html

### Install Ansible on Ubuntu

```
sudo apt update
sudo apt -y install software-properties-common
```

The following questions regarding geolocation and time zone will appear during installation.

```
Please select the geographic area in which you live. Subsequent configuration questions will narrow this down by presenting a list of cities, representing the time zones in which they are located.

  1. Africa  2. America  3. Antarctica  4. Australia  5. Arctic  6. Asia  ...  13. Etc
Geographic area:　6 (Asia)

Please select the city or region corresponding to your time zone.

  1. Aden  2. Almaty  3.Aman  ...  84. Ust-Nera
Time zone: 35 (Jakarta)
```

```
sudo apt-add-repository --yes --update ppa:ansible/ansible
sudo apt -y install ansible
```
