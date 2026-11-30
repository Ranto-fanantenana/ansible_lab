# Vérification BGP et MPLS

Le rôle `bgp_mpls_check` est un contrôle en lecture seule pour les routeurs
Cisco IOS. Il exécute `show ip bgp summary` et `show mpls ldp neighbor`,
affiche les sorties, puis échoue si un voisin BGP IPv4 n'est pas établi ou
si aucun voisin MPLS LDP opérationnel n'est détecté.

## Utilisation

Lancer le playbook avec un inventaire contenant le groupe `routeur` et des
identifiants fournis de manière sécurisée :

```powershell
ansible-playbook -i host.yml bgp_mpls_status.yml
```

Le contrôleur doit disposer de la collection `cisco.ios` et les routeurs
doivent prendre en charge les commandes IOS utilisées par le rôle.
