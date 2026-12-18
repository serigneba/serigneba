# Salut, moi c'est Serigne Ba 👋

**Ingénieur systèmes et support applicatif · Développeur full stack · Dakar, Sénégal**

Depuis 2022, j'assure le support N1/N2 des applications métier d'un opérateur télécom Tier-1 et j'administre les serveurs qui les font tourner. Ce métier m'a appris à diagnostiquer vite, à garder un service debout et à expliquer simplement ce qui se passe. À côté, je développe et je mets en production mes propres applications web, de la base de données jusqu'au déploiement. Les deux se nourrissent : je code en pensant à celui qui devra le supporter, et je supporte en comprenant le code.

> 🇬🇧 *Systems & application support engineer and full stack developer based in Dakar, Senegal. 4 years of L1/L2 support and Linux administration for a Tier-1 telecom operator, plus web apps I build and ship myself (React, TypeScript, Java/Spring, PostgreSQL, Docker). Open to remote roles.*

---

## 🧰 Support applicatif et systèmes

- **Support N1/N2** des applications métier d'un opérateur Tier-1 (assurance, centre d'appels, gestion de la fidélité) : qualification, diagnostic, suivi dans ServiceNow jusqu'à la clôture, escalade N3 au fournisseur avec un dossier complet
- **Analyse de causes racines et post-mortems**, rédaction des procédures et de la documentation technique
- **Administration Linux** (RedHat, CentOS, Ubuntu) et Windows Server : patching, suivi des vulnérabilités, requêtes SQL sur Oracle pour diagnostiquer les anomalies
- **Automatisation** (Bash, Python, PowerShell, Ansible, Terraform) : 60 % d'interventions manuelles en moins
- **Supervision** (Zabbix, Nagios, ELK) et alertes proactives : 45 % d'incidents récurrents en moins
- **Suivi de la qualité de service** avec des tableaux de bord Power BI

---

## 🚧 Mes projets de développement en cours

### 🌾 Agro Job Afrique : plateforme d'emploi et de services agricoles
Une plateforme qui met en relation travailleurs agricoles, exploitants, GIE, prestataires et conseillers (6 profils), avec annonces, messagerie et tableau de bord administrateur.

- **Front** : React 19, TypeScript, Vite, React Router, Zustand, Tailwind CSS, i18n FR/EN, cartes Leaflet, graphiques Recharts
- **Back** : API REST Spring Boot (Java 21), Spring Security + JWT, JPA, migrations Flyway, cache Redis, documentation OpenAPI
- **Temps réel** : messagerie WebSocket/STOMP pour le web et un client mobile Flutter, avec filtrage anti-contournement
- **Données** : PostgreSQL (Neon), schéma dédié, pagination et validation sur tous les endpoints
- **Déploiement** : API conteneurisée avec Docker sur Render, front sur Netlify
- Plus de 110 commits sur le front et le back depuis novembre 2026

🔒 Le site n'est pas encore public : je peux vous en faire une démo sur demande.

### 🕌 Darra Nourou Darayni : gestion des cotisations d'un dahira
Une application web mobile pour gérer les membres, les mensualités, les cotisations du Grand Magal de Touba et les dépenses, en français et en wolof.

- Connexion par numéro de téléphone et code d'invitation à usage unique (bloqué après 5 essais)
- **Paiement Wave** : validation manuelle par l'administrateur, ou paiement automatique via l'API Wave Business avec vérification de la signature du webhook et protection contre le double comptage
- **Rappels WhatsApp** pré-remplis (pourcentage payé, reste, retards)
- **Sécurité dans la base** : règles Row Level Security PostgreSQL, les membres lisent, seul l'administrateur écrit
- Import et export CSV, reçus PDF
- **Stack** : JavaScript + Vite, Supabase (PostgreSQL, Auth, Edge Functions en TypeScript), Cloudflare, tâche planifiée GitHub Actions

### 🧺 Jaay Pro : vendre ses récoltes par WhatsApp *(en cours)*
Un service qui aide les producteurs à publier leurs récoltes par message ou vocal WhatsApp (wolof ou français), à voir un prix indicatif et à trouver des acheteurs vérifiés, avec paiement bloqué jusqu'à la livraison.

- API Python FastAPI, SQLAlchemy, migrations Alembic, PostgreSQL
- Webhook WhatsApp Cloud API avec vérification de signature HMAC
- Tests pytest et lint ruff lancés à chaque push par GitHub Actions

---

## 🛠️ Mes outils

- **Support et ITSM** : ServiceNow, Jira, ITIL 4, Incident et Problem Management, Power BI
- **Systèmes et réseaux** : Linux (RedHat, CentOS, Ubuntu), Windows Server, Active Directory, VMware, TCP/IP, VPN, Firewall
- **Supervision et automatisation** : Zabbix, Nagios, ELK, Bash, Python, PowerShell, Ansible, Terraform
- **Front** : HTML, CSS, JavaScript, TypeScript, React, Vite, Tailwind CSS
- **Back** : Java / Spring Boot, Python / FastAPI, TypeScript côté serveur (Supabase Edge Functions), API REST, WebSocket, JWT
- **Bases de données** : PostgreSQL, Oracle (SQL), Supabase, Redis
- **Cloud et déploiement** : AWS, Docker, GitHub Actions, Netlify, Render, Cloudflare
- **Intégrations** : Wave, WhatsApp Cloud API

## 💼 Mon parcours en bref

- **Ingénieur systèmes et support applicatif**, ATOS Sénégal, projet pour un opérateur télécom Tier-1 (depuis 2022) : Linux, SQL, automatisation, supervision, gestion des incidents
- **Coordinateur digital**, association FJD (depuis 2024) : projets numériques et formation aux outils digitaux
- **Diplôme d'ingénieur** en technologies de l'information et des télécommunications, ESP / UCAD (2021)
- **Certifications** : AWS Cloud Practitioner, ITIL 4 Foundation, Kubernetes Essentials

## 📫 Me contacter

- ✉️ baserigne41@gmail.com

Français, anglais, wolof. Disponible pour du télétravail.
