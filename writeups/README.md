# Write-ups Root-Me

Ce dossier centralise mes write-ups des challenges résolus sur [Root-Me](https://www.root-me.org).

## Règles

- Aucun flag n'est jamais publié, conformément aux règles de Root-Me.
- Chaque write-up suit le [template réutilisable](./template-writeup-rootme.md).
- Recherche personnelle d'au moins 30-45 min avant consultation d'un indice ou d'un write-up existant.

## Organisation

```
writeups/
├── template-writeup-rootme.md
├── programmation/
│   └── writeup-rootme-programmation-[nom-challenge].md
├── web-client-serveur/
│   └── writeup-rootme-web-[nom-challenge].md
├── reseau/
├── cryptanalyse/
├── forensic/
└── systeme/
```

Nommage : `writeup-rootme-[categorie]-[nom-challenge].md` (kebab-case).

## Lien avec le labo

Certains challenges (Réseau, Système) prennent tout leur sens une fois le labo Hyper-V opérationnel (OPNsense, GLPI, Zabbix) — voir dossier [`vms/`](../vms/) pour la documentation associée.
