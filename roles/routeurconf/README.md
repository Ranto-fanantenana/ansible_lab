# Router loopbacks and OSPF

This idempotent role configures the loopback interfaces, serial interface, and
OSPF process from `routeurconf_`-prefixed host and group variables. It targets
only the `routeur` inventory group.

```shell
ansible-playbook -i host.yml routeurconf.yml --check
```

IOS network modules do not provide a complete simulation of device behavior;
review the rendered diff and target before applying configuration.
