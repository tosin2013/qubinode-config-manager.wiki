**update ansible modules**
```
ansible-galaxy install -r "${HOME}/qubinode-installer/playbooks/requirements.yml" --force
```

To run qubinode config management via python
```
sudo -E  python3 lib/qubinode_ansible_runner.py qubinode-config-management.yml
```