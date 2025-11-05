# ANSIBLE PLAYBOOK TEMPLATE
for automation and eficency

## How to install
install python3:
```
sudo apt install python3
sudo apt install software-properties-common
```

install ansible:
```
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
ansible --version
```

## How to use
edit ```inventory.ini```, check the documentation https://docs.ansible.com

run:
```
ansible-playbook -i inventory.ini ansible-script.yml
```