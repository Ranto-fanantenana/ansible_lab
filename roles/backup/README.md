# IOS configuration backup

The `backup` role saves the running configuration on the Ansible control node
under `backup/generated/`, with restrictive directory and file permissions.
Generated configurations are ignored by Git because they may contain
credential hashes and private network details.

Run it only with the secret-free `host.yml` inventory and credentials supplied
through a secure local mechanism:

```shell
ansible-playbook -i host.yml backup.yml
```
