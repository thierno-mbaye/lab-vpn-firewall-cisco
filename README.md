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

![Topologie complète](01_topologie_complete.png)

La topologie est composée de deux sites reliés par un lien WAN simulant internet :

- **Site Siège (vert)** : 2 PCs utilisateurs, 1 switch, 1 routeur/firewall, 1 serveur Web en DMZ
- **Site Agence (jaune)** : 2 PCs utilisateurs, 1 switch, 1 routeur/firewall
- **WAN (rouge)** : liaison Serial entre les deux routeurs — tout le trafic qui y passe est chiffré via le tunnel VPN

### Plan d'adressage IP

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
 ip address 192.168.10.1 255.255.255.0
 no shutdown

interface GigabitEthernet0/0/1
 ip address 172.16.0.1 255.255.255.0
 no shutdown

interface Serial0/1/0
 ip address 10.0.0.1 255.255.255.252
 clock rate 64000
 no shutdown
```

![Config Router Siege](02_config_router_siege.png.png)

**Router-Agence :**

```
interface GigabitEthernet0/0/0
 ip address 192.168.20.1 255.255.255.0
 no shutdown

interface Serial0/1/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
```

![Config Router Agence](03_config_router_agence.png)

---

### Étape 2 — Configuration IP des postes clients

Chaque PC et le serveur reçoivent une adresse IP statique avec comme passerelle l'interface du routeur local.

| Appareil | IP | Masque | Passerelle |
|----------|-----|--------|------------|
| PC0 (Siège) | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 (Siège) | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 (Agence) | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC3 (Agence) | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| Server0 (DMZ) | 172.16.0.10 | 255.255.255.0 | 172.16.0.1 |

![IP PC0 Siège](04_ip_pc0_siege.png)
![IP PC1 Siège](05_ip_pc1_siege.png)
![IP PC2 Agence](06_ip_pc2_agence.png)
![IP PC3 Agence](07_ip_pc3_agence.png)
![IP Server DMZ](08_ip_server_dmz.png)

---

### Étape 3 — Routage statique

Par défaut, un routeur ne connaît que les réseaux directement connectés. Il faut lui indiquer comment atteindre les réseaux distants.

**Router-Siege :**
```
ip route 192.168.20.0 255.255.255.0 10.0.0.2
```

**Router-Agence :**
```
ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 172.16.0.0 255.255.255.0 10.0.0.1
```

![Show IP Route Siège](13_show_ip_route_siege.png)
![Show IP Route Agence](14_show_ip_route_agence.png)

**Premier ping inter-sites validé :**

![Premier ping inter-site](09_premier_ping_inter_site_routage.png.png)

---

### Étape 4 — Tunnel VPN IPsec site-à-site

Le routage fonctionne mais le trafic circule en clair sur le WAN. IPsec chiffre tout le trafic inter-sites en **AES-256**.

IPsec fonctionne en 2 phases :
- **Phase 1 (ISAKMP)** : les deux routeurs s'authentifient via une clé partagée et négocient les paramètres de chiffrement
- **Phase 2 (IPsec)** : le tunnel chiffré est créé — tout le trafic entre les deux LANs est encapsulé et chiffré

**Configuration Router-Siege :**

```
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 2
 lifetime 86400

crypto isakmp key VPNthierno123 address 10.0.0.2
crypto ipsec transform-set MYSET esp-aes 256 esp-sha-hmac

ip access-list extended VPN-TRAFFIC
 permit ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255

crypto map MYMAP 10 ipsec-isakmp
 set peer 10.0.0.2
 set transform-set MYSET
 match address VPN-TRAFFIC

interface Serial0/1/0
 crypto map MYMAP
```

![Config IPsec Router Siege](10_config_ipsec_router_siege.png.png)
![Config IPsec Router Siege suite](10bis_config_ipsec_router_siege.png.png)

**Configuration Router-Agence :**

![Config IPsec Router Agence](12_config_ipsec_router_agence.png.png)

**Tunnel ACTIVE — paquets chiffrés et déchiffrés ✅ :**

![ISAKMP SA Actif](11_isakmp_ipsec_sa_actif.png.png)
![IPsec SA Actif](11bis_isakmp_ipsec_sa_actif.png)

---

### Étape 5 — ACL de sécurité

Les ACL sont des listes de règles que le routeur applique pour autoriser ou bloquer le trafic.

#### ACL DMZ — LAN-TO-DMZ

Seuls le Siège et l'Agence peuvent accéder au serveur Web. Tout le reste est bloqué.

```
ip access-list extended LAN-TO-DMZ
 permit ip 192.168.10.0 0.0.0.255 172.16.0.0 0.0.0.255
 permit ip 192.168.20.0 0.0.0.255 172.16.0.0 0.0.0.255
 deny ip any any

interface GigabitEthernet0/0/1
 ip access-group LAN-TO-DMZ out
```

#### ACL WAN — WAN-FILTER

Protège les LANs internes depuis internet. Seul le trafic VPN est autorisé depuis le WAN.

```
ip access-list extended WAN-FILTER
 permit esp any any
 permit udp any any eq 500
 deny ip any 192.168.10.0 0.0.0.255
 deny ip any 192.168.20.0 0.0.0.255
 permit ip any any

interface Serial0/1/0
 ip access-group WAN-FILTER in
```

![Config ACL](15_config_acl.png)
![ACL WAN Filter](19_acl_wan_filter.png)

---

### Étape 6 — Tests de validation

**PC0 (Siège) → Serveur Web DMZ : 0% de perte ✅**

![Ping PC0 vers DMZ](16_ping_pc0_vers_dmz.png)

**PC2 (Agence) → Serveur Web DMZ : 0% de perte ✅**

![Ping PC2 vers DMZ](17_ping_pc2_vers_dmz.png)

**PC0 → PC2 via tunnel VPN après ACL WAN : 0% de perte ✅**

![Ping VPN après ACL WAN](18_ping_vpn_apres_acl_wan.png)

---

## ✅ Bilan des tests

| Test | Résultat |
|------|----------|
| Ping inter-sites Siège ↔ Agence | ✅ 0% de perte |
| Tunnel VPN IPsec AES-256 | ✅ ACTIVE |
| PC Siège → Serveur Web DMZ | ✅ 0% de perte |
| PC Agence → Serveur Web DMZ | ✅ 0% de perte |
| Protection LAN depuis internet | ✅ Bloqué |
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
