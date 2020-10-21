
# Qubinode Installer Instructions GitOps Process
Qubinode is for users wanting to stand up an RHEL based lab environment running on KVM.

[GitHub](https://github.com/Qubinode/qubinode-installer)

## How to run
**Get the qubinode installer code**
```
cd $HOME
curl -OL https://raw.githubusercontent.com/tosin2013/qubinode-installer/release-2.4.3/lib/get_qubinode.sh
chmod +x get_qubinode.sh
# review code 
vim get_qubinode.sh
./get_qubinode.sh
```
**cd into qubinode-installer folder** 

**Fork the ansible runner configs repo**  
* https://github.com/tosin2013/ansible-runner-configs

**Clone the ansible-runner-configs repo**
```
git clone https://github.com/yourgithubusername/ansible-runner-configs.git
```
**configure_secerts.yml**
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

**Configure Machine Variables** 
```
curl -k -i -H "Content-Type: application/json" --data '@ansible-runner-configs/system_vars/server1/rhel8_host_vars' https://localhost:5001/api/v1/playbooks/qubinode-config-management.yml -X POST
```

**Configure variables for KVM deployment**
```
curl -k -i -H "Content-Type: application/json" --data '@ansible-runner-configs/kvm_vars/server1' https://localhost:5001/api/v1/playbooks/qubinode-config-management.yml -X POST
```

**Download qcow images**  
RHEL IMAGE: https://access.redhat.com/downloads/content/479/ver=/rhel---8/8.2/x86_64/product-software
```
curl -OL https://download-ib01.fedoraproject.org/pub/fedora/linux/releases/32/Cloud/x86_64/images/Fedora-Cloud-Base-32-1.6.x86_64.qcow2
curl -OL https://cloud.centos.org/centos/8/x86_64/images/CentOS-8-GenericCloud-8.2.2004-20200611.2.x86_64.qcow2
```

**Copy qcow images to qubinode installer folder**
```
scp rhel-8.2-x86_64-kvm.qcow2 admin@yourip:/home/admin/qubinode-installer
scp Fedora-Cloud-Base-32-1.6.x86_64.qcow2 admin@yourip:/home/admin/qubinode-installer
scp CentOS-8-GenericCloud-8.2.2004-20200611.2.x86_64.qcow2  admin@yourip:/home/admin/qubinode-installer
```

**Copy qcow images to /var/lib/libvirt/images**
```
sudo cp rhel-8.2-x86_64-kvm.qcow2 /var/lib/libvirt/images/
sudo cp Fedora-Cloud-Base-32-1.6.x86_64.qcow2 /var/lib/libvirt/images/
sudo cp CentOS-8-GenericCloud-8.2.2004-20200611.2.x86_64.qcow2 /var/lib/libvirt/images/
```

**Deploy KVM host using ansible runner**
```
export ANSIBLE_CONFIG="/home/admin/qubinode-installer/ansible.cfg"
sudo -E  python3 lib/qubinode_ansible_runner.py setup_kvmhost.yml
```


**Configure IDM server Variables**
*Server 3 contains static ip example*
```
curl -k -i -H "Content-Type: application/json" --data '@ansible-runner-configs/dns_vars/server1' https://localhost:5001/api/v1/playbooks/qubinode-config-management.yml -X POST
```

**Verify variables**
```
cat project/host_vars/idm_dns.yml
```

**Deploy IDM Server**
```
sudo -E  python3 lib/qubinode_ansible_runner.py idm_vm_deployment.yml
sudo -E  python3 lib/qubinode_ansible_runner.py idm_server.yml
```

**Optional: Delete IDM Server**
```
sudo -E  python3 lib/qubinode_ansible_runner.py idm_vm_deployment.yml --extravars '{"vm_teardown": true}'
```

**Create variables for rhel8 vm**
```
curl -k -i -H "Content-Type: application/json" --data '@ansible-runner-configs/vm_vars/rhel8_example' https://localhost:5001/api/v1/playbooks/qubinode-config-management.yml -X POST
```

**Test variables**
```
cat playbooks/host_vars/rhel8_example.yml 
```

**Deploy VM**
```
sudo -E python3 lib/qubinode_ansible_runner.py  rhel.yml --extravars '{ "rhel_name": "rhel8_example"}'
```

**Option to delete VM**
```
sudo -E  python3 lib/qubinode_ansible_runner.py  rhel.yml --extravars '{"rhel_name": "rhel8_example", "vm_teardown": true} '
```

**Create variables for Fedora 32 vm**
```
curl -k -i -H "Content-Type: application/json" --data 'ansible-runner-configs/vm_vars/fedora32_example' https://localhost:5001/api/v1/playbooks/qubinode-config-management.yml -X POST
```

**Test variables**
```
cat playbooks/host_vars/fedora32_example.yml 
```

**Deploy VM**
```
sudo -E python3 lib/qubinode_ansible_runner.py  deploy_vm.yml --extravars '{ "generic_name": "fedora32_example"}'
```

**Option to delete VM**
```
sudo -E  python3 lib/qubinode_ansible_runner.py  deploy_vm.yml --extravars '{"generic_name": "fedora32_example", "vm_teardown": true}'
```

**Create variables for CentOS 8 vm**
```
curl -k -i -H "Content-Type: application/json" --data 'ansible-runner-configs/vm_vars/centos8_example' https://localhost:5001/api/v1/playbooks/qubinode-config-management.yml -X POST
```

**Test variables**
```
cat playbooks/host_vars/centos8_example.yml 
```

**Deploy VM**
```
sudo -E python3 lib/qubinode_ansible_runner.py  deploy_vm.yml --extravars '{ "generic_name": "centos8_example"}'
```

**Option to delete VM**
```
sudo -E  python3 lib/qubinode_ansible_runner.py  deploy_vm.yml --extravars '{"generic_name": "centos8_example", "vm_teardown": true}'
```
## Result 
```
 $ sudo virsh list 
 Id    Name                           State
----------------------------------------------------
 19    qbn-dns01                      running
 39    rhel8_example                  running
 51    fedora32_example               running
 54    centos8_example                running
```
## VM inventory result 
```
cat inventory/hosts 
all:
  children:
    qbn-dns01:
      hosts:
        qbn-dns01:
          ansible_host: 192.168.1.10
          ansible_user: admin
    rhel8_example:
      hosts:
        rhel8_example:
          ansible_host: 192.168.1.11
          ansible_user: admin
    fedora32_example:
      hosts:
        fedora32_example:
          ansible_host: 192.168.1.12
          ansible_user: admin
    centos8_example:
      hosts:
        centos8_example:
          ansible_host: 192.168.1.13
          ansible_user: admin
```

## To-Do 
Test KVM curl command
```
curl -k -i -H "Content-Type: application/json" --data '{"configure_kvm_host": true, "admin_user": "admin"}' https://localhost:5001/api/v1/playbooks/qubinode-config-management.yml -X POST
```





