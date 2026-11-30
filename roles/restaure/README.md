# Guarded configuration restore

`restore.yml` targets the `switch` group, runs one device at a time, asks for a
backup filename, and requires the operator to type `APPLY`. The role accepts
only a simple `.cfg` filename inside the ignored `backup/generated/` directory
and merges it with `cisco.ios.ios_config`; it does not run `configure replace`
or execute an operating-system `scp` command.

Review the backup and target before confirming. This playbook is intentionally
not available through the deployment workflow.
