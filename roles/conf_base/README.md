# Optional IOS baseline

The role sets the inventory hostname and an informational banner. User
accounts and the enable secret are optional and must be supplied through an
encrypted Vault file; the tasks suppress secret-bearing output.

The VTY allowlist is also opt-in. Define
`conf_base_vty_permitted_networks` as IOS standard-ACL `permit` statements
only after confirming the management source network, or the ACL could lock
out operators. The role has no default accounts or passwords and does not use
IOS type-7 `service password-encryption` as a security control.
