# Switch VLANs and trunks

The role uses `switch_conf_`-prefixed inventory variables to create VLANs,
configure per-switch SVI addresses, and merge trunk settings on the `switch`
group. VLAN 20 is intentionally shut down; trunk allowlists include only
active VLANs 10 and 30.

Review platform support and the rendered diff before applying the configuration.
