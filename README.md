# Portfolio Réseau & Labs Cisco (Packet Tracer)

Bienvenue sur mon dépôt de travaux pratiques réseau. Ce portfolio regroupe mes laboratoires de conception, de configuration et de dépannage d'architectures d'entreprise réalisés sous **Cisco Packet Tracer**.

> 🎯 **Objectif professionnel :** Démontrer ma maîtrise des fondamentaux de l'administration réseau (niveau CCNA) et appliquer dès aujourd'hui les standards de documentation utilisés en production (plans d'adressage IPAM, schémas de topologie, procédures de recette et gestion des incidents).

## 🛠️ Compétences Techniques Démontrées

* **Commutation (Switching) :** VLANs, 802.1Q (Trunking), VTP, Spanning Tree Protocol (STP / RSTP), EtherChannel (LACP / PAgP), Port Security.
* **Routage (Routing) :** Routage statique, Routage Inter-VLAN (Router-on-a-Stick & SVI Layer 3), OSPFv2 (aire unique et multi-aire), RIPv2, HSRP (redondance de passerelle).
* **Services IP :** DHCP (Serveur & Relay Agent), NAT / PAT, DNS, NTP, Syslog, SNMP.
* **Sécurité & Administration :** Listes de contrôle d'accès (ACL Standard et Étendues), SSHv2, sécurisation des accès console/VTY.

> [!NOTE]
> Ce référentiel représente la feuille de route complète de ce portfolio. Les technologies qui ne figurent pas encore dans le catalogue font l'objet de laboratoires actuellement en préparation. 

---

## 📂 Catalogue des Labs

| # | Projet / Lab | Technologies Clés | Fichiers | Statut |
| :--- | :--- | :--- | :--- | :---: |
| **01** | [Segmentation d'un réseau d'entreprise](./01-switching-vlans) | VLANs, Trunk 802.1Q, Router-on-a-Stick, DHCP, ACL | [Doc](./01-switching-vlans/README.md) • [.pkt](./01-switching-vlans/lab-vlans-router-on-a-stick.pkt) | ✅ Terminé |
|**02**| [Routage OSPF à zone multiple](./02-ospf-multiarea)|OSPF| [Doc](./02-ospf-multiarea/README.md) • [.pkt](./02-ospf-multiarea/lab-ospf-multiarea.pkt) |🚧 En cours|
|**03**|[Routage inter-vlan avec Switch L3 - SVI](./03-svi)|VLAN, SVI, ACL, DHCP| - |🗓️ Planifié|

## 📋 Standards de Documentation Appliqués
Chaque dossier de lab respecte une structure normalisée proche des **LLD (Low-Level Design)** d'entreprise :
1. **Topologie visuelle :** Schéma clair incluant les zones réseau, les identifiants d'équipements et les interfaces.
2. **Plan d'adressage (IPAM) :** Tableau exhaustif des sous-réseaux, VLANs, passerelles et rôles.
3. **Configuration commentée :** Commandes clés structurées + sauvegarde complète des fichiers `running-config` dans un sous-dossier `/configs`.
4. **Cahier de recette :** Preuves de validation (`show`, `ping`, `traceroute`) et retour d'expérience sur les problèmes résolus.

---

## 📫 Contact
* **LinkedIn :** [Hasiniaina ANDRINIRINA](https://www.linkedin.com/in/hasiniaina-andrinirina-aab014416/)
* **Email :** hasiniainanics@gmail.com
* **Certification visée :** Cisco Certified Network Associate (CCNA 200-301)
