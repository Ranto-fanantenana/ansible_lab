# Ansible Cisco IOS lab

This repository contains read-only IOS checks, repeatable configuration roles,
configuration backup/restore playbooks, and a hardware-free Molecule test for
BGP/MPLS output parsing.

## Requirements

Use a Linux control node (or WSL on Windows), install the Python requirements,
and install the Cisco IOS collection:

```shell
python3 -m pip install -r requirements-dev.txt
ansible-galaxy collection install -r requirements.yml
```

`host.yml` is the only supported inventory. It contains lab addressing but no
credentials. Supply device credentials through Ansible Vault locally or the
protected GitHub `cisco-lab` environment for manual deployments. Never use the
legacy `hosts` inventory or commit a Vault password file.

## Read-only checks

```shell
ansible-playbook -i host.yml bgp_mpls_status.yml --syntax-check
ansible-playbook -i host.yml bgp_mpls_status.yml
ansible-playbook -i host.yml deviceinfos.yml
ansible-playbook -i host.yml ioscommand.yml
```

These plays use `cisco.ios` read-only modules and still require valid lab
credentials at execution time.

## Configuration and backups

`routeurconf.yml`, `switchconf.yml`, `vlans.yml`, and `cfg_base.yml` use
idempotent IOS configuration modules. Review their target groups and variables
before running. `backup.yml` writes protected backups under the ignored
`backup/generated/` directory. `restore.yml` is a manually prompted, guarded
merge of a selected backup; it does not run in CI or in the deployment
workflow.

Any optional user or enable secrets used by `cfg_base.yml` must come from an
encrypted local Vault file or an approved secret store. The role deliberately
contains no default credentials.

For local use, create an ignored encrypted group-vars file with
`mkdir -p group_vars/all` followed by
`ansible-vault create group_vars/all/vault.yml`; the repository `.gitignore`
excludes that path. Keep the Vault password outside the repository.

## Validation

```shell
ansible-playbook -i host.yml bgp_mpls_status.yml --syntax-check
ansible-lint
molecule test --scenario-name default
```

Molecule validates representative IOS BGP and LDP outputs locally; it does not
connect to Cisco devices. CI also syntax-checks the repository playbooks and
keeps pull-request checks read-only.

## Former lab exercises

The former one-off command and facts exercises are consolidated into
`ioscommand.yml` and `deviceinfos.yml`. The Vault exercise is documented above
instead of shipping a Vault password. The former router OSPF, switch VLAN,
backup, restore, and BGP/MPLS ideas remain in their corresponding playbooks and
roles.
