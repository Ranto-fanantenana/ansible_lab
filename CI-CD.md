# CI/CD Cisco Ansible

## Vérification continue

`.github/workflows/ansible-ci.yml` s'exécute sur les pull requests, les pushes
vers `main` et à la demande. Elle installe Ansible et la collection `cisco.ios`,
vérifie la syntaxe du contrôle BGP/MPLS, exécute `ansible-lint`, puis lance
`molecule test --scenario-name default`.

Le scénario Molecule utilise un hôte local et des sorties IOS simulées. Il
valide les états BGP établis, BGP `Active`, l'absence de voisins BGP et
l'absence de voisin LDP opérationnel. Aucun équipement ni identifiant réseau
n'est requis en CI. Il s'appuie sur le driver `delegated` intégré à Molecule
(driver par défaut, selon le [guide officiel d'installation](https://docs.ansible.com/projects/molecule/installation/));
aucun paquet de driver externe n'est nécessaire.

## Déploiement manuel

`.github/workflows/cisco-deploy.yml` ne déploie rien automatiquement après un
merge. Un opérateur autorisé doit lancer **Cisco deployment** depuis `main`,
choisir `routeurconf.yml` ou `switchconf.yml`, puis choisir une cible
compatible : `routeur`, `R1` ou `R2` pour la configuration routeur; `S1` pour
la configuration switch actuelle.

Préparer dans les paramètres GitHub du dépôt :

1. Un environnement `cisco-lab` avec approbateurs requis.
2. Les secrets d'environnement `CISCO_USERNAME`, `CISCO_PASSWORD` et
   `CISCO_ENABLE_PASSWORD`.
3. Un runner Linux auto-hébergé et protégé portant les labels
   `self-hosted`, `linux` et `cisco-lab`, avec accès réseau au lab et les clés
   SSH des équipements dans `known_hosts`.

Le déploiement utilise `host.yml`, ne journalise pas les identifiants et
refuse les playbooks ou cibles non autorisés. L'inventaire `hosts` ne doit pas
être utilisé : il contient des identifiants historiques en clair. Les
playbooks `cfg_base.yml` et `vlans.yml` ne sont pas autorisés au déploiement
par ce workflow.

## Développement local

```powershell
python -m pip install -r requirements-dev.txt
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i host.yml bgp_mpls_status.yml --syntax-check
ansible-lint bgp_mpls_status.yml roles/bgp_mpls_check
molecule test --scenario-name default
```
