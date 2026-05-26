# 🔐 Lab VPN Firewall Cisco — Réseau Multi-Sites Sécurisé

> Déploiement d'un réseau d'entreprise multi-sites avec tunnel VPN IPsec site-à-site, firewall, segmentation LAN/DMZ/WAN et ACL — réalisé sous Cisco Packet Tracer 8.2.

---

## 📋 Contexte et objectifs

Dans une entreprise avec plusieurs sites distants, les données qui transitent entre les sites passent par internet. Sans protection, n'importe qui peut intercepter et lire ces données.

Ce lab répond à cette problématique en construisant :
- Un réseau d'entreprise réaliste avec **deux sites distants** (Siège et Agence)
- Un **tunnel VPN IPsec chiffré en AES-256** pour sécuriser les communications inter-sites
- Une **DMZ** (zone démilitarisée) pour isoler le serveur Web du réseau interne
- Des **règles ACL strictes** pour contrôler qui peut accéder à quoi

---

## 🗺️ Architecture

![Topologie complète](screenshots/01_topologie_complete.png)

La topologie est composée de deux sites reliés par un lien WAN simulant internet :

- **Site Siège (vert)** : 2 PCs utilisateurs, 1 switch, 1 routeur/firewall, 1 serveur Web en DMZ
- **Site Agence (jaune)** : 2 PCs utilisateurs, 1 switch, 1 routeur/firewall
- **WAN (rouge)** : liaison Serial entre les deux routeurs simulant internet — tout le trafic qui y passe est chiffré via le tunnel VPN

### Plan d'adressage IP

Chaque réseau a sa propre plage d'adresses, comme des quartiers distincts dans une ville :

| Réseau | Plage | Rôle |
|--------|-------|------|
| LAN Siège | 192.168.10.0/24 | Postes utilisateurs du Siège |
| LAN Agence | 192.168.20.0/24 | Postes utilisateurs de l'Agence |
| DMZ | 172.16.0.0/24 | Serveur Web isolé |
| WAN | 10.0.0.0/30 | Liaison inter-routeurs (internet simulé) |

---

## 🚀 Étapes de configuration

### Étape 1 — Configuration IP des routeurs

La première étape consiste à donner une adresse IP à chaque interface des routeurs. Chaque routeur a 3 interfaces :
- **Gi0/0/0** : connectée au switch du site (réseau local)
- **Gi0/0/1** : connectée au serveur Web (DMZ) — uniquement sur Router-Siege
- **Se0/1/0** : connectée au WAN (internet simulé)

**Router-Siege :**

```
interface GigabitEthernet0/0/0
 ip address 192.168.10.1 255.255.255.0   ← passerelle du LAN Siège
 no shutdown

interface GigabitEthernet0/0/1
 ip address 172.16.0.1 255.255.255.0     ← passerelle de la DMZ
 no shutdown

interface Serial0/1/0
 ip address 10.0.0.1 255.255.255.252     ← côté WAN
 clock rate 64000
 no shutdown
```

![Config Router Siege](screenshots/02_config_router_siege_png.png)

**Router-Agence :**

```
interface GigabitEthernet0/0/0
 ip address 192.168.20.1 255.255.255.0   ← passerelle du LAN Agence
 no shutdown

interface Serial0/1/0
 ip address 10.0.0.2 255.255.255.252     ← côté WAN
 no shutdown
```

![Config Router Agence](screenshots/03_config_router_agence.png)

---

### Étape 2 — Configuration IP des postes clients

Chaque PC et le serveur reçoivent une adresse IP statique dans leur réseau respectif, avec comme passerelle l'interface du routeur local.

| Appareil | IP | Masque | Passerelle |
|----------|-----|--------|------------|
| PC0 (Siège) | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 (Siège) | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 (Agence) | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC3 (Agence) | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| Server0 (DMZ) | 172.16.0.10 | 255.255.255.0 | 172.16.0.1 |

![IP PC0 Siège](screenshots/04_ip_pc0_siege.png)
![IP PC1 Siège](screenshots/05_ip_pc1_siege.png)
![IP PC2 Agence](screenshots/06_ip_pc2_agence.png)
![IP PC3 Agence](screenshots/07_ip_pc3_agence.png)
![IP Server DMZ](screenshots/08_ip_server_dmz.png)

---

### Étape 3 — Routage statique

Par défaut, un routeur ne connaît que les réseaux directement connectés à ses interfaces. Il faut lui indiquer explicitement comment atteindre les réseaux distants via des **routes statiques**.

**Router-Siege** : pour atteindre le LAN Agence, passe par 10.0.0.2 (Router-Agence)
```
ip route 192.168.20.0 255.255.255.0 10.0.0.2
```

**Router-Agence** : pour atteindre le LAN Siège et la DMZ, passe par 10.0.0.1 (Router-Siege)
```
ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 172.16.0.0 255.255.255.0 10.0.0.1
```

Les tables de routage confirment que chaque routeur connaît tous les réseaux :

![Show IP Route Siège](screenshots/13_show_ip_route_siege.png)
![Show IP Route Agence](screenshots/14_show_ip_route_agence.png)

**Validation — premier ping inter-sites réussi :**

À ce stade, les deux sites peuvent se joindre. Le trafic transite mais n'est pas encore chiffré.

![Premier ping inter-site](screenshots/09_premier_ping_inter_site_routage_png.png)

---

### Étape 4 — Tunnel VPN IPsec site-à-site

Le routage fonctionne mais le trafic circule **en clair** sur le WAN. N'importe qui entre les deux routeurs pourrait intercepter les données. On met en place un tunnel VPN IPsec pour chiffrer tout le trafic inter-sites.

IPsec fonctionne en **2 phases** :

**Phase 1 (ISAKMP)** — Les deux routeurs s'authentifient mutuellement grâce à une clé partagée secrète (`VPNthierno123`) et négocient les paramètres de chiffrement. C'est comme une poignée de main sécurisée.

**Phase 2 (IPsec)** — Une fois authentifiés, ils créent le tunnel chiffré en AES-256. Tout le trafic entre les deux LANs est encapsulé et chiffré dans ce tunnel.

**Configuration Router-Siege :**

```
! Phase 1 - Authentification
crypto isakmp policy 10
 encryption aes 256      ← chiffrement AES 256 bits
 hash sha                ← intégrité SHA
 authentication pre-share ← authentification par clé partagée
 group 2
 lifetime 86400

crypto isakmp key VPNthierno123 address 10.0.0.2  ← clé secrète + IP de l'autre routeur

! Phase 2 - Chiffrement du tunnel
crypto ipsec transform-set MYSET esp-aes 256 esp-sha-hmac

! Définir quel trafic entre dans le tunnel (Siège ↔ Agence)
ip access-list extended VPN-TRAFFIC
 permit ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255

! Regrouper et appliquer sur l'interface WAN
crypto map MYMAP 10 ipsec-isakmp
 set peer 10.0.0.2
 set transform-set MYSET
 match address VPN-TRAFFIC

interface Serial0/1/0
 crypto map MYMAP
```

![Config IPsec Router Siege](screenshots/10_config_ipsec_router_siege_png.png)
![Config IPsec Router Siege suite](screenshots/10bis_config_ipsec_router_siege_png.png)

**Configuration Router-Agence** (symétrique — IPs inversées) :

![Config IPsec Router Agence](screenshots/12_config_ipsec_router_agence_png.png)

**Vérification du tunnel — statut ACTIVE ✅ :**

La commande `show crypto isakmp sa` confirme que la Phase 1 est établie (QM_IDLE = tunnel actif).
La commande `show crypto ipsec sa` montre que des paquets sont bien chiffrés (`#pkts encrypt: 3`) et déchiffrés (`#pkts decrypt: 3`) — la preuve que le trafic passe dans le tunnel.

![ISAKMP SA Actif](screenshots/11_isakmp_ipsec_sa_actif_png.png)
![IPsec SA Actif](screenshots/11bis_isakmp_ipsec_sa_actif.png)

---

### Étape 5 — ACL de sécurité

Les ACL (Access Control Lists) sont des listes de règles que le routeur applique pour **autoriser ou bloquer** le trafic. Le routeur lit les règles dans l'ordre et s'arrête à la première qui correspond.

#### ACL 1 — LAN-TO-DMZ : protection du serveur Web

Objectif : seuls les utilisateurs du Siège et de l'Agence peuvent accéder au serveur Web. Le serveur ne peut pas initier de connexion vers les LANs internes.

```
ip access-list extended LAN-TO-DMZ
 permit ip 192.168.10.0 0.0.0.255 172.16.0.0 0.0.0.255  ← Siège → DMZ : autorisé
 permit ip 192.168.20.0 0.0.0.255 172.16.0.0 0.0.0.255  ← Agence → DMZ : autorisé
 deny ip any any                                          ← tout le reste : bloqué

interface GigabitEthernet0/0/1
 ip access-group LAN-TO-DMZ out   ← appliquée en sortie vers le serveur
```

#### ACL 2 — WAN-FILTER : protection des LANs depuis internet (Bonus)

Objectif : personne depuis internet ne peut accéder directement aux réseaux internes. Seul le trafic VPN est autorisé depuis le WAN.

```
ip access-list extended WAN-FILTER
 permit esp any any              ← trafic VPN chiffré (ESP) : autorisé
 permit udp any any eq 500       ← négociation IKE du VPN : autorisée
 deny ip any 192.168.10.0 0.0.0.255  ← accès direct au LAN Siège : bloqué
 deny ip any 192.168.20.0 0.0.0.255  ← accès direct au LAN Agence : bloqué
 permit ip any any               ← reste du trafic : autorisé

interface Serial0/1/0
 ip access-group WAN-FILTER in   ← appliquée en entrée depuis le WAN
```

![Config ACL](screenshots/15_config_acl.png)
![ACL WAN Filter — toutes les règles avec compteurs](screenshots/19_acl_wan_filter.png)

Les compteurs de matches confirment que les règles sont bien actives et appliquées au trafic réel.

---

### Étape 6 — Tests de validation

**Test 1 — PC0 (Siège) → Serveur Web DMZ : 0% de perte ✅**

Le PC du Siège accède bien au serveur Web isolé en DMZ.

![Ping PC0 vers DMZ](screenshots/16_ping_pc0_vers_dmz.png)

**Test 2 — PC2 (Agence) → Serveur Web DMZ : 0% de perte ✅**

Le PC de l'Agence accède aussi au serveur Web, en passant par le tunnel VPN.

![Ping PC2 vers DMZ](screenshots/17_ping_pc2_vers_dmz.png)

**Test 3 — PC0 → PC2 via tunnel VPN après mise en place des ACL WAN : 0% de perte ✅**

Le tunnel VPN fonctionne toujours correctement après l'ajout de l'ACL WAN-FILTER. Les règles ESP et ISAKMP permettent au VPN de passer.

![Ping VPN après ACL WAN](screenshots/18_ping_vpn_apres_acl_wan.png)

---

## ✅ Bilan des tests

| Test | Résultat |
|------|----------|
| Ping inter-sites Siège ↔ Agence | ✅ 0% de perte |
| Tunnel VPN IPsec AES-256 | ✅ ACTIVE |
| PC Siège → Serveur Web DMZ | ✅ 0% de perte |
| PC Agence → Serveur Web DMZ | ✅ 0% de perte |
| Protection LAN depuis internet (WAN-FILTER) | ✅ Bloqué |
| VPN fonctionnel après ACL WAN | ✅ 0% de perte |

---

## 🛠️ Technologies utilisées

- **Cisco Packet Tracer 8.2**
- **Cisco IOS** — ISR4331, 2960-24TT
- **IPsec / IKEv1** — tunnel VPN site-à-site
- **AES-256 / SHA** — chiffrement et intégrité
- **ACL étendues Cisco** — filtrage du trafic
- **Segmentation LAN/DMZ/WAN** — isolation des zones réseau

---

## 💡 Compétences développées

- Concevoir et câbler une topologie réseau multi-sites
- Configurer le routage statique inter-sites
- Déployer un tunnel VPN IPsec site-à-site (Phase 1 + Phase 2)
- Écrire des ACL Cisco pour protéger une DMZ et filtrer le WAN
- Valider une configuration réseau avec des tests de connectivité

---

## 👤 Auteur

**Thierno Mbaye**  
Mastère Expert IT — Réseaux, Systèmes & Cybersécurité | École IRIS Paris  
[LinkedIn](https://linkedin.com/in/thierno-mbaye) • [Portfolio](https://thierno-mbaye.github.io) • [GitHub](https://github.com/thierno-mbaye)
