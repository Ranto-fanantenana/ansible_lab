# CI/CD Cisco Ansible

## Vérification continue

`.github/workflows/ansible-ci.yml` s'exécute sur les pull requests, les pushes
vers `main` et à la demande. Il installe Ansible et `cisco.ios`, syntax-check
tous les playbooks racine, lint les rôles et playbooks, puis lance le scénario
Molecule par défaut. Les tests de parsing BGP/MPLS utilisent des sorties IOS
simulées et n'accèdent à aucun équipement.

Le scénario Molecule utilise son driver délégué intégré par défaut : aucune
section `driver` ni aucun plugin Docker n'est nécessaire.

## Déploiement manuel protégé

`.github/workflows/cisco-deploy.yml` ne peut être lancé que manuellement depuis
`main`. Le job référence explicitement l'environnement GitHub `cisco-lab`,
utilise un runner Linux auto-hébergé protégé et n'autorise que
`routeurconf.yml` ou `switchconf.yml` avec des cibles compatibles.

Configurer l'environnement GitHub `cisco-lab` avec les approbateurs requis et
les secrets `CISCO_USERNAME`, `CISCO_PASSWORD` et
`CISCO_ENABLE_PASSWORD`. Le runner doit posséder les clés SSH de confiance des
équipements dans `known_hosts`; le contrôle des clés SSH reste activé.
Les identifiants sont écrits temporairement avec des permissions restrictives,
ne sont pas journalisés et sont supprimés après le déploiement.

Les autres playbooks de configuration, dont `cfg_base.yml`, `vlans.yml` et
`restore.yml`, ne sont volontairement pas autorisés par ce workflow.

## Inventaire et secrets

Utiliser exclusivement `host.yml`, qui contient l'adressage du lab mais aucun
identifiant. Les secrets locaux doivent être conservés dans un fichier Vault
ignoré par Git, chiffré avec un mot de passe stocké hors du dépôt. Ne jamais
réintroduire un inventaire avec credentials, un mot de passe Vault, une
configuration sauvegardée ou une clé privée dans le dépôt.

Les sauvegardes locales sont écrites dans `backup/generated/`, dossier ignoré
par Git. Les sauvegardes peuvent contenir des informations sensibles; les
protéger et les transférer par un canal contrôlé.

## Exécution locale

Depuis un contrôleur Linux ou WSL :

```shell
python3 -m pip install -r requirements-dev.txt
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i host.yml bgp_mpls_status.yml --syntax-check
ansible-lint
molecule test --scenario-name default
```
