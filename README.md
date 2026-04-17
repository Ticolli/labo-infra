# labo-infra 🖥️

Infrastructure réseau virtuelle montée sous Hyper-V à des fins d'apprentissage
et de démonstration de compétences sysadmin/réseau.

## Architecture

```mermaid
graph TD
    Internet --> Firewall
    Firewall --> DMZ
    Firewall --> LAN
    LAN --> DHCP
    LAN --> GLPI
    LAN --> Supervision
    LAN --> Client1
    LAN --> Client2
    LAN --> Kali
    DMZ --> WebServer
```

## Stack technique

- **Hyperviseur** : Hyper-V (Windows)
- **DHCP/DNS** : isc-dhcp-server (Debian 12)
- **Gestion de parc** : GLPI + FusionInventory (Debian 12)
- **Supervision** : Zabbix (Debian 12)
- **DMZ** : nginx (Debian 12)
- **Clients** : Debian 12 Desktop
- **Sécurité / Pentest** : Kali Linux (challenges Root-Me)

## Structure du repo


```
labo-infra/
├── docs/          → documentation technique par service
├── configs/       → fichiers de configuration
├── screenshots/   → captures d'écran
└── writeups/      → challenges Root-Me documentés
```


## Lancer la documentation en local

Ouvrir avec VSCode

## Writeups Root-Me

Voir [writeups/README.md](writeups/README.md) pour la liste des challenges documentés.
