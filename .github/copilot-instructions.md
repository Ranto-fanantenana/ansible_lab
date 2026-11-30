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
- Follow Ansible's official variable-naming rules: use lowercase letters,
  numbers, and underscores; start names with a letter or underscore; prefer
  descriptive `snake_case`; and avoid reserved names. Prefix variables owned
  by a role with that role's name and an underscore. For this repository's
  `bgp_mpls_check` role, use the `bgp_mpls_check_` prefix, including for
  registered results and variables passed through `include_role` or
  `import_role`.
- Before suppressing an `ansible-lint` violation, consult the official
  [var-naming rule documentation](https://docs.ansible.com/projects/lint/rules/var-naming/).
  Prefer correcting the name; if an exception is necessary, use a narrow
  `# noqa: var-naming[no-role-prefix]` on the affected task with a reason.
  Never disable the rule globally or use a blanket suppression.
- Preserve existing variable names unless all references are updated together.
- Use `host.yml` as the secret-free inventory. The legacy `hosts` inventory
  contains credentials and must not be used by automation or copied into new
  files. Rotate any credentials that have been exposed.
- Never add passwords, enable secrets, private keys, or decrypted Vault data
  to source files, workflow logs, or test fixtures. Use Ansible Vault locally
  and protected GitHub environment secrets for deployment.

## Required validation and deployment safety

- Declare collection dependencies in `requirements.yml`.
- Molecule's built-in delegated driver is the default, as described in the
  [official installation guide](https://docs.ansible.com/projects/molecule/installation/):
  omit the `driver` section when using it. Do not install `molecule-plugins`
  just for delegated; add only the plugin package required by any explicitly
  selected alternative driver.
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
