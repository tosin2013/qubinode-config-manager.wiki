# Qubinode Installer Instructions for the qubinode config manager

## Qubinode Installer
Qubinode is for users wanting to stand up an RHEL based lab environment running on KVM.

[GitHub](https://github.com/Qubinode/qubinode-installer)


1. start with the configure_secerts.yml 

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

2. Configure host vars for machine 
This will generate required host files for your VM
**Using Ansible runner API**
```
curl -k -i -H "Content-Type: application/json" --data '{"collect_generic_info": true}' https://localhost:5001/api/v1/playbooks/qubinode-config-management.yml -X POST
```

**Using Ansible runner python script** 
```
sudo python3 lib/qubinode_ansible_runner.py qubinode-config-management.yml  --extravars '{"collect_generic_info": true}'
```

**Using Ansible** 
```
sudo ansible-playbook  playbooks/qubinode-config-management.yml --extra-vars "collect_generic_info=true"
```

3. Configure KVM variables
```
ansible-playbook  playbooks/qubinode-config-management.yml --extra-vars "configure_kvm_host=true"
```

4. Configure IDM Variables
```
ansible-playbook  playbooks/qubinode-config-management.yml --extra-vars "configure_idm_info=true" --extra-vars "vm_teardown=false"
```

5. Configure RHEL VM Variables
```
cat >extra_vars.json<<EOF
{
   "cloud_init_vm_image": "rhel-server-7.8-x86_64-kvm.qcow2",
   "vm_teardown": false,
   "vm_recreate": false,
   "configure_rhel_vm_info": true,
   "expand_os_disk": "no",
   "rhel_7_hash": null,
   "rhel_8_hash": null,
   "rhel_release": 7,
    "rhel_enable": true,
    "rhel_extra_storage": [
       {
          "enable": false,
          "size": ""
       }
    ],
    "rhel_group": "rhel",
    "rhel_recreate": false,
    "rhel_root_disk_size": "20G",
    "rhel_vcpu": 1,
   "rhel_memory": 800,
   "rhel_name": "rhel7_example",
   "update_etc_resolv": "no",
   "vm_root_disk_size": "{{ rhel_server_vm.rhel_root_disk_size }}"
}
EOF

ansible-playbook  playbooks/qubinode-config-management.yml  -e "@extra_vars.json"
```

6. Configure Generic VM Variables
```
1. start with the configure_secerts.yml 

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

2. Configure host vars for machine 
Thhis will generate required host files for 
```
ansible-playbook  playbooks/qubinode-config-management.yml --extra-vars "collect_generic_info=true"
```

3. Configure KVM variables
```
ansible-playbook  playbooks/qubinode-config-management.yml --extra-vars "configure_kvm_host=true"
```

4. Configure IDM Variables
```
ansible-playbook  playbooks/qubinode-config-management.yml --extra-vars "configure_idm_info=true" --extra-vars "vm_teardown=false"
```

5. Configure RHEL VM Variables
```
cat >extra_vars.json<<EOF
{
   "cloud_init_vm_image": "rhel-server-
1. start with the configure_secerts.yml 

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

2. Configure host vars for machine 
Thhis will generate required host files for 
```
ansible-playbook  playbooks/qubinode-config-management.yml --extra-vars "collect_generic_info=true"
```

3. Configure KVM variables
```
ansible-playbook  playbooks/qubinode-config-management.yml --extra-vars "configure_kvm_host=true"
```

4. Configure IDM Variables
```
ansible-playbook  playbooks/qubinode-config-management.yml --extra-vars "configure_idm_info=true" --extra-vars "vm_teardown=false"
```

5. Configure RHEL VM Variables
```
cat >extra_vars.json<<EOF
{
   "cloud_init_vm_image": "rhel-server-7.8-x86_64-kvm.qcow2",
   "vm_teardown": false,
   "vm_recreate": false,
   "configure_rhel_vm_info": true,
   "expand_os_disk": "no",
   "rhel_7_hash": null,
   "rhel_8_hash": null,
   "rhel_release": 7,
    "rhel_enable": true,
    "rhel_extra_storage": [
       {
          "enable": false,
          "size": ""
       }
    ],
    "rhel_group": "rhel",
    "rhel_recreate": false,
    "rhel_root_disk_size": "20G",
    "rhel_vcpu": 1,
   "rhel_memory": 800,
   "rhel_name": "rhel7_example",
   "update_etc_resolv": "no",
   "vm_root_disk_size": "{{ rhel_server_vm.rhel_root_disk_size }}"
}
EOF

ansible-playbook  playbooks/qubinode-config-management.yml  -e "@extra_vars.json"
```

6. Configure Generic VM Variables
```
cat >extra_vars.json<<EOF
{
   "configure_generic_vm_info": true,
   "cloud_init_vm_image_url": "https://download.fedoraplaybooks.org/pub/fedora/linux/releases/32/Cloud/x86_64/images/Fedora-Cloud-Base-32-1.6.x86_64.raw.xz",
   "expand_os_disk": "no",
   "generic_hash": null,
   "generic_release": "Fedora-Cloud-Base-32-1.6",
   "generic_enable": true,
   "generic_extra_storage": [
      {
         "enable": false,
         "size": ""
      }
   ],
   "generic_group": "generic",
   "generic_memory": 800,
   "generic_name": "genericbox-example",
   "generic_recreate": false,
   "generic_root_disk_size": "20G",
   "vm_teardown": false,
   "generic_vcpu": 1,
   "update_etc_resolv": "no",
   "vm_root_disk_size": "{{ generic_server_vm.generic_root_disk_size }}"
}
EOF

ansible-playbook  playbooks/qubinode-config-management.yml  -e "@extra_vars.json"
```7.8-x86_64-kvm.qcow2",
   "vm_teardown": false,
   "vm_recreate": false,
   "configure_rhel_vm_info": true,
   "expand_os_disk": "no",
   "rhel_7_hash": null,
   "rhel_8_hash": null,
   "rhel_release": 7,
    "rhel_enable": true,
    "rhel_extra_storage": [
       {
          "enable": false,
          "size": ""
       }
    ],
    "rhel_group": "rhel",
    "rhel_recreate": false,
    "rhel_root_disk_size": "20G",
    "rhel_vcpu": 1,
   "rhel_memory": 800,
   "rhel_name": "rhel7_example",
   "update_etc_resolv": "no",
   "vm_root_disk_size": "{{ rhel_server_vm.rhel_root_disk_size }}"
}
EOF

ansible-playbook  playbooks/qubinode-config-management.yml  -e "@extra_vars.json"
```

6. Configure Generic VM Variables
```
cat >extra_vars.json<<EOF
{
   "configure_generic_vm_info": true,
   "cloud_init_vm_image_url": "https://download.fedoraplaybooks.org/pub/fedora/linux/releases/32/Cloud/x86_64/images/Fedora-Cloud-Base-32-1.6.x86_64.raw.xz",
   "expand_os_disk": "no",
   "generic_hash": null,
   "generic_release": "Fedora-Cloud-Base-32-1.6",
   "generic_enable": true,
   "generic_extra_storage": [
      {
         "enable": false,
         "size": ""
      }
   ],
   "generic_group": "generic",
   "generic_memory": 800,
   "generic_name": "genericbox-example",
   "generic_recreate": false,
   "generic_root_disk_size": "20G",
   "vm_teardown": false,
   "generic_vcpu": 1,
   "update_etc_resolv": "no",
   "vm_root_disk_size": "{{ generic_server_vm.generic_root_disk_size }}"
}
EOF

ansible-playbook  playbooks/qubinode-config-management.yml  -e "@extra_vars.json"
```
cat >extra_vars.json<<EOF
{
   "configure_generic_vm_info": true,
   "cloud_init_vm_image_url": "https://download.fedoraplaybooks.org/pub/fedora/linux/releases/32/Cloud/x86_64/images/Fedora-Cloud-Base-32-1.6.x86_64.raw.xz",
   "expand_os_disk": "no",
   "generic_hash": null,
   "generic_release": "Fedora-Cloud-Base-32-1.6",
   "generic_enable": true,
   "generic_extra_storage": [
      {
         "enable": false,
         "size": ""
      }
   ],
   "generic_group": "generic",
   "generic_memory": 800,
   "generic_name": "genericbox-example",
   "generic_recreate": false,
   "generic_root_disk_size": "20G",
   "vm_teardown": false,
   "generic_vcpu": 1,
   "update_etc_resolv": "no",
   "vm_root_disk_size": "{{ generic_server_vm.generic_root_disk_size }}"
}
EOF

ansible-playbook  playbooks/qubinode-config-management.yml  -e "@extra_vars.json"
```