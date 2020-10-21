# Qubinode Installer Instructions for Developers

## Qubinode Installer
Qubinode is for users wanting to stand up an RHEL based lab environment running on KVM.

[GitHub](https://github.com/Qubinode/qubinode-installer)


### 1. start with the configure_secerts.yml 

**using Ansible runner API**
```
cat >extra_vars.json<<EOF
{
   "admin_user": "${USER}",
   "configure_secerts": true,
   "rhsm_username": "yourusername",
   "rhsm_password": "changeme",
   "rhsm_pass": "changeme",
   "rhsm_org": "",
   "rhsm_activationkey": "",
   "admin_user_password": "changeme",
   "idm_ssh_user": "yourusername",
   "idm_dm_pwd": "thisisaveryL0ngpaSSw0rd",
   "idm_admin_pwd": "changeme"
}
EOF
# example url request 
curl -k -i -H "Content-Type: application/json" --data '@extra_vars.json' https://localhost:5001/api/v1/playbooks/qubinode-config-management.yml -X POST

rm extra_vars.json
```

**using Ansible runner**
```
cat >env/extravars<<EOF
{
   "admin_user": ${USER},
   "configure_secerts": true,
   "rhsm_username": "yourusername",
   "rhsm_password": "changeme",
   "rhsm_pass": "{{ rhsm_password }}",
   "rhsm_org": "",
   "rhsm_activationkey": "",
   "admin_user_password": "changeme",
   "idm_ssh_user": "yourusername",
   "idm_dm_pwd": 'thisisaveryL0ngpaSSw0rd',
   "idm_admin_pwd": "changeme"
}
EOF

# use python3 playbook via ansible runner 
sudo python3 lib/qubinode_ansible_runner.py  qubinode-config-management.yml

rm env/extravars
```

**using Ansible w/o runner**
```
cat >extra_vars.json<<EOF
{
   "admin_user": ${USER},
   "configure_secerts": true,
   "rhsm_username": "yourusername",
   "rhsm_password": "changeme",
   "rhsm_pass": "{{ rhsm_password }}",
   "rhsm_org": "",
   "rhsm_activationkey": "",
   "admin_user_password": "changeme",
   "idm_ssh_user": "yourusername",
   "idm_dm_pwd": 'thisisaveryL0ngpaSSw0rd',
   "idm_admin_pwd": "changeme"
}
EOF
# use ansible playbook command 
sudo ansible-playbook  playbooks/qubinode-config-management.yml -e "@extra_vars.json" 
rm extra_vars.json
```

The above command options will result in the file below.
```
env/passwords 
```

### 2. Configure host vars for machine 
This will generate required host files for your VM  
**Using Ansible runner API**
```
curl -k -i -H "Content-Type: application/json" --data '{"collect_generic_info": true, "admin_user": "${USER}"}' https://localhost:5001/api/v1/playbooks/qubinode-config-management.yml -X POST
```

**Using Ansible runner python script** 
```
cat >env/extravars<<EOF
{
   "admin_user": ${USER},
   "collect_generic_info": true
}
EOF

# use python3 playbook via ansible runner 
sudo python3 lib/qubinode_ansible_runner.py  qubinode-config-management.yml

rm env/extravars
```

**Using Ansible** 
```
cat >extra_vars.json<<EOF
{
   "admin_user": ${USER},
   "collect_generic_info": true,
}
EOF

# use ansible playbook command 
sudo ansible-playbook  playbooks/qubinode-config-management.yml -e "@extra_vars.json" 

rm extra_vars.json
```
**Result**
```
on RHEL 8 
cat inventory/rhel8_hosts_vars

on Fedora 
cat inventory/fedora32_hosts_vars
```

### 3. Configure KVM variables
This will generate required host files for  [deploy-kvm-vm](https://github.com/Qubinode/deploy-kvm-vm) role that will be used to configure kvm and network.  
**Using Ansible runner python script** 
```
cat >env/extravars<<EOF
{
   "admin_user": ${USER},
   "configure_kvm_host": true
}
EOF

# use python3 playbook via ansible runner 
sudo python3 lib/qubinode_ansible_runner.py  qubinode-config-management.yml

rm env/extravars
```

**Using Ansible** 
```
cat >extra_vars.json<<EOF
{
   "admin_user": ${USER},
   "configure_kvm_host": true,
}
EOF

# use ansible playbook command 
sudo ansible-playbook  playbooks/qubinode-config-management.yml -e "@extra_vars.json" 

rm extra_vars.json
```

**TESTING: Using Ansible runner API**
```
curl -k -i -H "Content-Type: application/json" --data '{"configure_kvm_host": true, "admin_user": "${USER}"}' https://localhost:5001/api/v1/playbooks/qubinode-config-management.yml -X POST
```

**Result**
```
cat inventory/kvm_host.yml 
```