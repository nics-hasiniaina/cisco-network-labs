# Configuration de routage OSPF avec zone multiple

## 1. Contexte et Objectifs

- **Besoin métier / technique:** Configurer le routage dynamique pour simplifier les tâches d'administration et diminuer les risques de panne totale dans le grand réseau
- **Téchnologie utilisée:** OSPF

## 2. Topologie réseau

![Schéma de la topologie](./lab-ospf-multiarea.png)

## 3. Plan d'Adressage (IPAM)

| Équipement | Interface | VLAN | Adresse IP / Masque | Passerelle | Description / Rôle |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **R1** | Gi0/0 | N/A | 10.10.10.1/30 | N/A | Lien vers R3 |
| **R1** | Gi0/1 | N/A | 20.20.20.1/30 | N/A | Lien vers R2 |
| **R2** | Gi0/0 | N/A | 20.20.20.2/30 | N/A | Lien vers R1 |
| **R2** | Gi0/1 | N/A | 30.30.30.1/30 | N/A | Lien vers R3 |
| **R3** | Gi0/0 | N/A | 30.30.30.2/30 | N/A | Lien vers R2 |
| **R3** | Gi0/1 | N/A | 20.20.20.2/30 | N/A | Lien vers R1 |
| **R2** | Gi0/2 | N/A | 1.1.1.1/30 | N/A | Lien vers R4 |
| **R3** | Gi0/2 | N/A | 2.2.2.1/30 | N/A | Lien vers R6 |
| **R4** | Gi0/0 | N/A | 1.1.1.2/30 | N/A | Border router entre area **0** et **1** - Lien vers R2 |
| **R4** | Gi0/1 | N/A | 192.168.10.1/24 | N/A | Border router entre area **0** et **1** - Lien vers R5 |
| **R5** | Gi0/0 | N/A | 192.168.10.1/24 | N/A | Lien vers R4 |
| **R6** | Gi0/0 | N/A | 2.2.2.2/30 | N/A | Border router entre area **0** et **2** - Lien vers R3 |
| **R6** | Gi0/1 | N/A | 192.168.20.1/24 | N/A | Border router entre area **0** et **2** - Lien vers R7 |
| **R7** | Gi0/0 | N/A | 192.168.20.2/24 | N/A | Lien vers R6 |

## 4. Déploiement et configuration clé

*(Note : Les configurations complètes sont disponibles dans le dossier [**/configs**](./configs))*

### Routeur R1

```ios

```