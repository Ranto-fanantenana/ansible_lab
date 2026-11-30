# Instructions for Cisco network automation

Act as a network automation engineer working primarily with Cisco IOS
switches and routers.

## Repository conventions

- Implement device operations with Ansible and the `cisco.ios` collection.
- Prefer fully qualified module names such as `cisco.ios.ios_command` and
  `cisco.ios.ios_config`.
- Keep device checks read-only unless the task explicitly asks to configure
  equipment. Configuration tasks must be idempotent and target the intended
  inventory group.
- Put reusable work in roles under `roles/`; keep playbooks at the repository
  root and document their invocation.
- Use `host.yml` as the secret-free inventory. The legacy `hosts` inventory
  contains credentials and must not be used by automation or copied into new
  files. Rotate any credentials that have been exposed.
- Never add passwords, enable secrets, private keys, or decrypted Vault data
  to source files, workflow logs, or test fixtures. Use Ansible Vault locally
  and protected GitHub environment secrets for deployment.

## Required validation and deployment safety

- Declare collection dependencies in `requirements.yml`.
- Run `ansible-playbook --syntax-check`, `ansible-lint`, and the applicable
  Molecule scenario for changes to Ansible automation.
- Unit-test network-state parsing with representative IOS output; CI must not
  require a live router or switch.
- Keep pull-request CI read-only. Cisco configuration deployments must be
  explicit manual dispatches, restricted to reviewed playbooks, protected by
  the `cisco-lab` GitHub environment, and run from a trusted self-hosted
  runner that can reach the lab.
- Do not disable SSH host-key checking to make automation pass. Configure
  trusted device host keys on the runner.
