# Salut, moi c'est Serigne Ba 👋

**Développeur full stack (React, TypeScript, Java/Spring, PostgreSQL), ingénieur télécoms de formation, basé à Dakar.**

Je construis des applications web utiles pour des gens réels au Sénégal : une plateforme d'emploi agricole, une application de gestion de cotisations payées par Wave, et un service de vente de récoltes par WhatsApp. Je viens de quatre ans d'infrastructure et de support applicatif chez un opérateur télécom, ce qui me donne de bons réflexes sur la fiabilité, la sécurité et le déploiement.

> 🇬🇧 *Full stack developer based in Dakar, Senegal. I build web apps with React, TypeScript, Java/Spring and PostgreSQL, ship them myself (Docker, Netlify, Cloudflare, Render) and care about security and clear documentation. Open to remote roles.*

---

## 🚧 Ce sur quoi je travaille en ce moment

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

## 🛠️ Ma boîte à outils

**Front** : HTML, CSS, JavaScript, TypeScript, React, Vite, Tailwind CSS
**Back** : Java / Spring Boot, Python / FastAPI, TypeScript côté serveur (Supabase Edge Functions), API REST, WebSocket, JWT
**Bases de données** : PostgreSQL, Supabase, Redis, Oracle (SQL)
**Déploiement et ops** : Docker, GitHub Actions, Netlify, Render, Cloudflare, AWS, Linux, Bash, Ansible, Terraform
**Intégrations** : Wave, WhatsApp Cloud API

## 💼 Mon parcours en bref

- **Ingénieur infrastructure et support applicatif**, ATOS Sénégal, projet pour un opérateur télécom Tier-1 (depuis 2022) : Linux, SQL, automatisation, supervision, gestion des incidents
- **Coordinateur digital**, association FJD (depuis 2024) : projets numériques et formation aux outils digitaux
- **Diplôme d'ingénieur** en technologies de l'information et des télécommunications, ESP / UCAD (2021)
- **Certifications** : AWS Cloud Practitioner, ITIL 4 Foundation, Kubernetes Essentials

## 📫 Me contacter

- ✉️ baserigne41@gmail.com

Français, anglais, wolof. Disponible pour du télétravail.
