# Configuration de routage OSPF avec zone multiple

## 1. Contexte et Objectifs

- **Besoin métier / technique:** Configurer le routage dynamique pour simplifier les tâches d'administration et diminuer les risques de panne totale dans le grand réseau
- **Technologie utilisée:** OSPF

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
| **R3** | Gi0/1 | N/A | 10.10.10.2/30 | N/A | Lien vers R1 |
| **R2** | Gi0/2 | N/A | 1.1.1.1/30 | N/A | Lien vers R4 |
| **R3** | Gi0/2 | N/A | 2.2.2.1/30 | N/A | Lien vers R6 |
| **R4** | Gi0/0 | N/A | 1.1.1.2/30 | N/A | Border router entre area **0** et **1** - Lien vers R2 |
| **R4** | Gi0/1 | N/A | 192.168.10.1/24 | N/A | Border router entre area **0** et **1** - Lien vers R5 |
| **R5** | Gi0/0 | N/A | 192.168.10.2/24 | N/A | Lien vers R4 |
| **R6** | Gi0/0 | N/A | 2.2.2.2/30 | N/A | Border router entre area **0** et **2** - Lien vers R3 |
| **R6** | Gi0/1 | N/A | 192.168.20.1/24 | N/A | Border router entre area **0** et **2** - Lien vers R7 |
| **R7** | Gi0/0 | N/A | 192.168.20.2/24 | N/A | Lien vers R6 |

## 4. Déploiement et configuration clé

>[!NOTE]
>Note : Cette section présente uniquement les configurations liées au protocole OSPF (processus, Router ID et association des réseaux aux différentes zones). La configuration des interfaces et l'attribution des adresses IP ont été effectuées au préalable. Les configurations complètes de chaque routeur sont disponibles dans le dossier *[**/configs**](./configs))*.

### Routeur R1

```ios
router ospf 1
 router-id 0.0.0.1
 network 10.10.10.0 0.0.0.3 area 0
 network 20.20.20.0 0.0.0.3 area 0
```

### Routeur R2

```ios
router ospf 1
 router-id 0.0.0.2
 network 20.20.20.0 0.0.0.3 area 0
 network 30.30.30.0 0.0.0.3 area 0
 network 1.1.1.0 0.0.0.3 area 0
```

### Routeur R3

```ios
router ospf 1
 router-id 0.0.0.3
 network 10.10.10.0 0.0.0.3 area 0
 network 30.30.30.0 0.0.0.3 area 0
 network 2.2.2.0 0.0.0.3 area 0
```

### Routeur R4 - ABR *(**A**rea **B**order **R**outer)*

```ios
router ospf 1
 router-id 0.0.0.4
 network 1.1.1.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 1
```

### Routeur R5

```ios
router ospf 1
 router-id 0.0.0.5
 network 192.168.10.0 0.0.0.255 area 1
```

### Routeur R6 - ABR *(**A**rea **B**order **R**outer)*

```ios
router ospf 1
 router-id 0.0.0.6
 network 2.2.2.0 0.0.0.3 area 0
 network 192.168.20.0 0.0.0.255 area 2
```

### Routeur R7

```ios
router ospf 1
 router-id 0.0.0.7
 network 192.168.20.0 0.0.0.255 area 2
```

## 5. Tests et Vérifications

- [x] Vérification des routes OSPF avec la commande `show ip route ospf` *(Routeur R7)*

```text
R7#show ip route ospf
     1.0.0.0/30 is subnetted, 1 subnets
O IA    1.1.1.0 [110/4] via 192.168.20.1, 00:48:54, GigabitEthernet0/0
     2.0.0.0/30 is subnetted, 1 subnets
O IA    2.2.2.0 [110/2] via 192.168.20.1, 00:49:04, GigabitEthernet0/0
     10.0.0.0/30 is subnetted, 1 subnets
O IA    10.10.10.0 [110/3] via 192.168.20.1, 00:48:54, GigabitEthernet0/0
     20.0.0.0/30 is subnetted, 1 subnets
O IA    20.20.20.0 [110/4] via 192.168.20.1, 00:48:54, GigabitEthernet0/0
     30.0.0.0/30 is subnetted, 1 subnets
O IA    30.30.30.0 [110/3] via 192.168.20.1, 00:48:54, GigabitEthernet0/0
O IA 192.168.10.0 [110/5] via 192.168.20.1, 00:48:54, GigabitEthernet0/0
```

 - **Résultat:** *Tous les routeurs sont accessibles depuis R7*

- [x] Vérification des **ABR** avec la commande `show ip ospf border-routers` *(Routeur R1)*

```text
R1#show ip ospf border-routers 
i 0.0.0.4 [2] via 20.20.20.2, GigabitEthernet0/1, ABR, Area 0, SPF 2
i 0.0.0.6 [2] via 10.10.10.2, GigabitEthernet0/0, ABR, Area 0, SPF 2
```

- **Résultat :** *Les deux **ABR** fonctionne bien et les routes inter-area existent déjà.*

- [x] Tracer la route entre **R5** et **R7** depuis **R5** avec la commande `traceroute 192.168.20.2`

```text
R5#traceroute 192.168.20.2
Type escape sequence to abort.
Tracing the route to 192.168.20.2

  1   192.168.10.1    0 msec    0 msec    0 msec    
  2   1.1.1.1         0 msec    0 msec    0 msec    
  3   30.30.30.2      0 msec    0 msec    0 msec    
  4   2.2.2.2         0 msec    0 msec    0 msec    
  5   192.168.20.2    0 msec    0 msec    0 msec  
```

 - **Résultat:** *Les paquets passe par les Routeurs **R4, R2, R3 et R6** avant d'arriver au routeur **R7***

- [x] Couper le lien entre **R2** et **R3** puis retracer la route

![Schéma de la topologie avec lien coupé](./lab-ospf-multiarea-test.png)

```text
R5#traceroute 192.168.20.2
Type escape sequence to abort.
Tracing the route to 192.168.20.2

  1   192.168.10.1    0 msec    0 msec    0 msec    
  2   1.1.1.1         0 msec    0 msec    0 msec    
  3   20.20.20.1      0 msec    0 msec    0 msec    
  4   10.10.10.2      0 msec    0 msec    0 msec    
  5   2.2.2.2         0 msec    0 msec    0 msec    
  6   192.168.20.2    0 msec    0 msec    0 msec    
```

 - **Résultat:** *Les paquets changer de chemin, ils passe par **R1** au lieu de passer directement de **R2** à **R3**. Ça prouve que OSPF a déjà fait son travail.*

## 6. Retour d'expéricence

### Difficultés rencontrées
Aucun problème majeur n'a été rencontré lors de la réalisation de ce Lab. Le déploiement et la configuration d'OSPF Multiarea se sont déroulés conformément aux objectifs définis.

### Points clés retenus

- *Importance d'un plan d'adressage IP cohérent avant le déploiement du routage dynamique.*
- *Rôle des ABR (Area Border Routers) dans la communication entre les différentes zones OSPF.*
- *Avantages du protocol OSPF.*
- *Importance de la vérification des routes après configuration.*

### Bilan
Ce Lab a permis de mettre en pratique le fonctionnement d'OSPF Multiarea, notamment la segmentation du réseau en plusieurs zones et le rôle des ABR dans l'échange des informations de routage.