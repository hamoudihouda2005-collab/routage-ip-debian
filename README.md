# Routage IP entre deux réseaux (VMware et Debian)

Projet réalisé en L3 Informatique (Systèmes et Réseaux), Université d'Évry Paris-Saclay, 2026-2027.

## Objectif
Faire communiquer deux machines situées sur des réseaux différents grâce à une machine Debian utilisée comme routeur, puis suivre le trajet des paquets avec Wireshark.

## Maquette

```
   A                          B (routeur)                          C
192.168.10.1 ---- R1 ---- 192.168.10.2 | 192.168.20.2 ---- R2 ---- 192.168.20.3
             192.168.10.0/24   ens33   |   ens36      192.168.20.0/24
                 (NAT)                                  (Host-Only)
```

| Machine | Adresse IP | Route par défaut |
|---|---|---|
| A | 192.168.10.1/24 | via 192.168.10.2 |
| B | 192.168.10.2/24 et 192.168.20.2/24 | aucune (réseaux directement connectés) |
| C | 192.168.20.3/24 | via 192.168.20.2 |

## Mise en place
1. Configuration des adresses IP et vérification avec `ip a` et `ip route`.
2. Identification des cartes NAT et Host-Only de B en comparant les adresses MAC de Linux et de VMware.
3. Ajout de B comme passerelle de A et de C.
4. Activation du routage sur B, en root :

```bash
sysctl -w net.ipv4.ip_forward=1
sysctl net.ipv4.ip_forward
```

Ce réglage est temporaire : il est perdu au redémarrage.

## Tests et analyse
Des captures ont été faites sur les deux interfaces de B, pour un ping et pour une connexion SSH de A vers C.

| Élément | Avant routage (ens33) | Après routage (ens36) |
|---|---|---|
| IP source et destination | A vers C | inchangées |
| TTL (requête ping) | 64 | 63 |
| MAC source | A | ens36 de B |
| MAC destination | ens33 de B | C |

Pour SSH, le même segment TCP SYN (port 34640 vers 22) est retrouvé sur les deux interfaces.

## Ce que j'ai appris
- Lire une table de routage et comprendre le rôle d'une passerelle.
- Activer le routage IPv4 sous Linux.
- Vérifier avec Wireshark que les adresses IP sont conservées, que les adresses MAC changent et que le TTL diminue à chaque routeur.
- Distinguer les cartes réseau NAT et Host-Only de VMware et les associer aux interfaces Linux grâce à leurs adresses MAC.

## Outils
Debian, VMware Workstation, Wireshark, SSH
