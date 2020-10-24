**update ansible modules**
```
ansible-galaxy install -r "${HOME}/qubinode-installer/playbooks/requirements.yml" --force
```

To run qubinode config management via python
```
sudo -E  python3 lib/qubinode_ansible_runner.py qubinode-config-management.yml
```

Get status of job
```
curl -k -i -H "Content-Type: application/json" --data '@qubinode-configs/system_vars/supermicro/rhel8_host_vars' https://localhost:5001/api/v1/playbooks/qubinode-config-management.yml -X POST| jq .data.play_uuid > jobid

curl -k -s https://localhost:5001/api/v1/playbooks/$(cat jobid | tr -d '"') | jq .
```
