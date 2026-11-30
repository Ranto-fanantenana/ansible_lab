# BGP and MPLS LDP health check

This role performs read-only IOS checks. It fails unless at least one IPv4 BGP
peer is established, no BGP peer is in a non-established state, and an
operational MPLS LDP neighbor is present.

The parsing rules are tested against representative IOS output in the default
Molecule scenario. CI does not connect to a router.

```shell
ansible-playbook -i host.yml bgp_mpls_status.yml
```
