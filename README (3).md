# Mini SOC – Détection d'Intrusions avec Suricata & ELK Stack

![Security](https://img.shields.io/badge/Security-SOC-blue)
![IDS](https://img.shields.io/badge/IDS-Suricata-orange)
![SIEM](https://img.shields.io/badge/SIEM-ELK%20Stack-green)
![Env](https://img.shields.io/badge/Env-VirtualBox-lightgrey)

## Présentation

Projet de construction d'un mini Security Operations Center (SOC) réalisé dans le cadre d'une formation en cybersécurité. L'objectif est de mettre en place une infrastructure de détection d'intrusions, de collecte de logs et de supervision de la sécurité réseau, en simulant des attaques réelles dans un environnement isolé.

---

## Architecture

```
┌─────────────────┐        Attaques        ┌─────────────────┐
│   Kali Linux    │ ─────────────────────► │  Ubuntu Server  │
│  (Attaquante)   │  Nmap / Hydra / SSH    │    (Cible)      │
└─────────────────┘                        └────────┬────────┘
                                                    │ Trafic réseau
                                                    ▼
                                           ┌─────────────────┐
                                           │   Serveur SOC   │
                                           │  Suricata (IDS) │
                                           │  Elasticsearch  │
                                           │    Logstash     │
                                           │     Kibana      │
                                           └─────────────────┘

Environnement : VirtualBox – Réseau interne isolé
```

---

## Stack Technique

| Composant | Rôle |
|-----------|------|
| **Suricata** | IDS – Analyse du trafic réseau en temps réel |
| **Elasticsearch** | Stockage et indexation des logs |
| **Logstash** | Collecte et normalisation des événements |
| **Kibana** | Visualisation des alertes et dashboards |
| **Kali Linux** | Machine attaquante (Nmap, Hydra) |
| **Ubuntu Server** | Machine cible |

---

## Attaques Simulées

| Attaque | Outil | Ports ciblés | Détectée |
|---------|-------|--------------|----------|
| Scan SYN | `nmap -sS` | 22, 80, 443 | ✅ |
| Scan complet | `nmap -A` | Tous | ✅ |
| Bruteforce SSH | `hydra` | 22 | ✅ |
| Détection OS/services | `nmap -O` | – | ✅ |

**IP attaquante identifiée :** `192.168.10.1`

---

## Fonctionnement

```
Trafic réseau
     │
     ▼
 Suricata  ──── Analyse des paquets ────► Génération d'alertes
     │
     ▼
 Logstash  ──── Collecte & normalisation des logs
     │
     ▼
 Elasticsearch ── Indexation & stockage
     │
     ▼
 Kibana ──────── Visualisation & analyse
```

1. **Suricata** surveille le trafic réseau et génère des alertes selon ses règles de détection
2. **Logstash** collecte les fichiers de logs Suricata (`eve.json`) et les normalise
3. **Elasticsearch** indexe les événements pour les rendre interrogeables
4. **Kibana** permet l'analyse visuelle : chronologie des attaques, fréquence des événements, IP sources

---

## Résultats

- Détection en temps réel des scans Nmap (SYN et complet)
- Identification du bruteforce SSH avec l'IP source `192.168.10.1`
- Visualisation des événements dans Kibana (timeline, fréquence par port)
- Analyse de la fréquence des connexions sur les ports 22, 80 et 443
- Mise en place d'un pipeline de logs fonctionnel Suricata → ELK

---

## Recommandations de Sécurité

Suite à l'analyse des événements détectés, les mesures suivantes sont recommandées :

- **Firewall** : filtrer les connexions entrantes non autorisées
- **Fail2ban** : bloquer automatiquement les IP en bruteforce SSH
- **Sécurisation SSH** : désactiver l'authentification par mot de passe, utiliser des clés RSA, changer le port par défaut

---

## Améliorations Envisagées

- [ ] Alertes automatiques (email / Slack) sur seuil d'événements
- [ ] Déploiement d'un honeypot pour attirer et analyser les attaquants
- [ ] Dashboards Kibana avancés (heatmap, top IP, timeline enrichie)
- [ ] Intégration de règles Suricata personnalisées

---

## Structure du Projet

```
mini-soc/
├── README.md
├── architecture.png
├── dashboards/
│   └── kibana_export.json
├── rules/
│   └── custom_suricata.rules
├── reports/
│   └── rapport_soc.pdf
└── screenshots/
    ├── kibana_dashboard.png
    ├── suricata_alerts.png
    └── timeline_incident.png
```

---

## Auteure

**Fadyl Adissa** – Étudiante en cybersécurité – HETIC Paris-Montreuil  
LinkedIn : [fadyl-adissa](https://linkedin.com/in/fadyl-adissa) · GitHub : [fadyl-adissa](https://github.com/fadyl-adissa)
