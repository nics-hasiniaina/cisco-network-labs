# Configuration de routage inter-vlans avec router on a stick

## 1. Contexte et objectifs
- **Besoin métier / technique :** Segmenter le réseau en 03 départements (IT, RH, INVITÉS), assurer l'assignation automatique d'adresse IP (DHCP), restriction de l'accès INVITÉS via ACL
- **Technologie utilisée :** 802.1Q (Trunking), Router-on-a-stick, DHCP, ACL

## 2. Topologie réseau

![Schéma de la  topologie](./lab-vlans-router-on-a-stick.png)

## 3. Plan d'Adressage (IPAM)


| Équipement | Interface | VLAN | Adresse IP / Masque | Passerelle | Description / Rôle |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | Gi0/0.10 | 10 | 192.168.10.1/24 | N/A | Passerelle VLAN 10 |
| **R1** | Gi0/0.20 | 20 | 192.168.20.1/24 | N/A | Passerelle VLAN 20 |
| **R1** | Gi0/0.30 | 30 | 192.168.30.1/24 | N/A | Passerelle VLAN 30 |
| **SW1** | Gi0/1 | Trunk | N/A | N/A | Liaison vers R1 |
| **PC - IT** | Fa0 | 10 | DHCP | DHCP | Poste client IT |
| **PC1 - RH** | Fa0 | 20 | DHCP | DHCP | Poste client RH |
| **PC2 - RH** | Fa0 | 20 | DHCP | DHCP | Poste client RH |
| **Server-PT** | Fa0 | 20 | 192.168.20.2/24 | 192.168.20.1 | Serveur web |
| **Laptop - Invité** | Fa0 | 30 | DHCP | DHCP | Poste client Invité |

## 4. Déploiement et configuration clé

*(Note : Les configurations complètes sont disponibles dans le dossier [**/configs**](./configs))*

### Commutateur SW1 (Création des VLANs, access et Trunk)

```ios
vlan 10
 name IT
vlan 20
 name RH
vlan 30 
 name INVITES
!
interface range fa0/1 - 8
 description Acces_IT
 switchport mode access
 switchport access vlan 10
interface range fa0/9 - 16
 description Acces_RH
 switchport mode access
 switchport access vlan 20
interface range fa0/17 - 24
 description Acces_INVITES
 switchport mode access
 switchport access vlan 30
!
interface gi0/1
 description Vers_R1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
```

### Routeur R1 (Sous-interfaces et DHCP)

```ios
interface gi0/0
 description Vers_SW1
 no shutdown
!
interface gi0/0.10
 description Passerelle_IT
 encapsulation dot1q 10
 ip address 192.168.10.1 255.255.255.0
! 
interface gi0/0.20
 description Passerelle_RH
 encapsulation dot1q 20
 ip address 192.168.20.1 255.255.255.0
!
interface gi0/0.30
 description Passerelle_INVITES
 encapsulation dot1q 30
 ip address 192.168.30.1 255.255.255.0
!
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp excluded-address 192.168.30.1
!
ip dhcp pool IT
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
!
ip dhcp pool RH
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
!
ip dhcp pool INVITES
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 8.8.8.8
!
access-list 100 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 101 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
access-list 100 permit ip any any
!
interface gi0/0.30
 ip access-group 100 in
```

## 5. Teste de Validation (Recette)

- [x] Vérification des VLANs (`show vlan brief`): les ports sont bien assignés

```text
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
10   IT                               active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Fa0/6, Fa0/7, Fa0/8
20   RH                               active    Fa0/9, Fa0/10, Fa0/11, Fa0/12
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
30   INVITES                          active    Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
```

- [x] Vérification des pools DHCP (`show ip dhcp pool`): les bailles sont bien configurées

```text
Pool IT :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 254
 Leased addresses               : 1
 Excluded addresses             : 3
 Pending event                  : none

 1 subnet is currently in the pool
 Current index        IP address range                    Leased/Excluded/Total
 192.168.10.1         192.168.10.1     - 192.168.10.254    1    / 3     / 254

Pool RH :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 254
 Leased addresses               : 2
 Excluded addresses             : 3
 Pending event                  : none

 1 subnet is currently in the pool
 Current index        IP address range                    Leased/Excluded/Total
 192.168.20.1         192.168.20.1     - 192.168.20.254    2    / 3     / 254

Pool INVITES :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 254
 Leased addresses               : 1
 Excluded addresses             : 3
 Pending event                  : none

 1 subnet is currently in the pool
 Current index        IP address range                    Leased/Excluded/Total
 192.168.30.1         192.168.30.1     - 192.168.30.254    1    / 3     / 254
```

- [x] Voir les adresses IP attribuées:

```text
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.10.11    0006.2A3B.2800           --                     Automatic
192.168.20.11    0040.0BE0.73CE           --                     Automatic
192.168.20.12    00E0.F713.28DA           --                     Automatic
192.168.30.2     00D0.BC51.3467           --                     Automatic
```

- [x] Vérifier l'ACL:

**(Pinguer le serveur dans le VLAN 20 depuis un laptop invité)**

```text
C:\>ping 192.168.20.2

Pinging 192.168.20.2 with 32 bytes of data:

Reply from 192.168.30.1: Destination host unreachable.
Reply from 192.168.30.1: Destination host unreachable.
Reply from 192.168.30.1: Destination host unreachable.
Reply from 192.168.30.1: Destination host unreachable.

Ping statistics for 192.168.20.2:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
```

**(Vérification avec `show access-lists` dans le routeur)**

```text
Extended IP access list 100
    10 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255 (12 match(es))
    20 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255 (8 match(es))
    30 permit ip any any (6 match(es))
```


## 6. Retour d'Expérience (Troubleshooting)

### Difficultés rencontrées

|Problème|Cause|Solution|
| :---: | :---: | :---: |
|Tous les traffics du VLAN 30 (INVITÉS) sont bloqués|ACL mal configuré|Ajout d'une nouvelle règle qui autorise les traffics vers les destinations non intérdites: `access-list 100 permit ip any any`|

### Points clés retenus

- *Importance de la segmentation du réseau en VLANs*
- *La restriction d'accès avec ACL etendu*
- *L'avantage du DHCP et du router on a stick*
- *Nécessité de vérifier les VLANs autorisés dans le port trunk*

### Bilan

Ce Lab m'a permis de mettre en pratique l'isolation des différentes services d'une entreprise, la mise en place des règles ACL afin de retreindre l'accès INVITÉS, et la configuration d'un serveur DHCP sur un routeur CISCO qui est vraiment indespensable pour gagner du temps. 