<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:E57000,100:007ACC&height=220&section=header&text=nickdesi&fontSize=78&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Open%20Data%20%E2%80%A2%20Basketball%20%E2%80%A2%20API%20%E2%80%A2%20Self-hosted&descAlignY=58&descAlign=50" alt="Header" />

### Builder open data à Clermont-Ferrand

Je transforme des besoins terrain en outils utiles, maintenus et utilisés.
<br />Basketball français, transport local, API typées et infrastructure self-hosted.

<br />

<a href="https://desimone.fr"><img src="https://img.shields.io/badge/desimone.fr-Portail-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="desimone.fr" /></a>
<a href="https://ffbb-api.desimone.fr"><img src="https://img.shields.io/badge/API%20FFBB-ffbb--data--client-3776AB?style=for-the-badge&logo=fastapi&logoColor=white" alt="API FFBB" /></a>
<a href="https://hoops63.desimone.fr"><img src="https://img.shields.io/badge/Hoops63-Blog%20basket-E57000?style=for-the-badge&logo=ghost&logoColor=white" alt="Hoops63" /></a>
<a href="https://gerzatlive.desimone.fr"><img src="https://img.shields.io/badge/Gerzat%20Live-Transport%20temps%20réel-007ACC?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Gerzat Live" /></a>
<a href="https://scba.desimone.fr"><img src="https://img.shields.io/badge/SCBA%20Bénévolat-PWA%20Club-10B981?style=for-the-badge&logo=react&logoColor=white" alt="SCBA Bénévolat" /></a>

<br />

<a href="https://github.com/sponsors/nickdesi"><img src="https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors" /></a>
<a href="https://ko-fi.com/nickdesi"><img src="https://img.shields.io/badge/Ko--fi-Soutenir-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi" /></a>

<br /><br />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&pause=1100&color=E57000&center=true&vCenter=true&width=760&lines=Je+pars+d%27un+besoin+terrain+%E2%86%92+je+livre+un+outil+qui+tourne;API+REST+%26+SDK+Python+pour+les+donn%C3%A9es+FFBB;Open+data+local%2C+basket+fran%C3%A7ais+et+infra+self-hosted;Pas+d%C3%A9veloppeur+de+m%C3%A9tier.+Builder+par+usage." alt="Typing SVG" />

</div>

---

## 🔗 Navigation rapide

[En bref](#-en-bref) • [Projets phares](#-projets-phares) • [Ma boucle](#-ma-boucle-de-construction) • [Stack](#-stack-du-moment) • [Stats](#-stats) • [Liens](#-open-data-utile-infra-maîtrisée)

---

## 👋 En bref

```
📍 Localisation    Clermont-Ferrand, Auvergne
🏀 Terrain         Basketball amateur, clubs, bénévoles, transport local
🎯 Approche        Simple, fiable, exploitable en production
🔧 Focus           Open data, FastAPI, Python, TypeScript, self-hosted
```

> Je ne construis pas des démos pour faire joli. Je construis des petits produits qui répondent à un vrai irritant et qui restent utiles après le premier lancement.

---

## 🚀 Projets phares

| Projet | Ce que c'est | Stack | Liens |
|:---|:---|:---|:---|
| 🏀 **API FFBB (`ffbb-data-client`)** | SDK Python async & API REST FastAPI pour les données publiques FFBB (scores live, classements, calendriers, clubs) | `Python` `FastAPI` `Pydantic v2` | [Repo](https://github.com/nickdesi/ffbb-data-client) • [API](https://ffbb-api.desimone.fr) • [PyPI](https://pypi.org/project/ffbb-data-client/) |
| 🚌 **Gerzat Live** | Transport temps réel hyperlocal pour Gerzat : départs bus T2C, trains TER, carte live, favoris & PWA | `TypeScript` `Next.js` | [Repo](https://github.com/nickdesi/BusTrainGerzat) • [App](https://gerzatlive.desimone.fr) |
| 🤝 **SCBA Bénévolat** | PWA de gestion du bénévolat (tables de marque, buvette, arbitrage) & covoiturage pour club FFBB | `React` `TypeScript` `Firebase` | [Repo](https://github.com/nickdesi/SCBA-Benevolat) • [App](https://scba.desimone.fr) |
| 🔥 **HOOPS63** | Média & GameCenter basket amateur du Puy-de-Dôme : chroniques, résultats & classements FFBB | `WordPress` `PHP` `Proxmox LXC` | [Site](https://hoops63.desimone.fr) |
| 🛡️ **unbound-adguard-installer** | DNS souverain en une commande (Unbound + AdGuard Home, DoT port 853, DNSSEC, `< 60 MB` RAM) | `Alpine Linux` `Shell` `Proxmox` | [Repo](https://github.com/nickdesi/unbound-adguard-installer) |
| 🌦️ **Infoclimat HACS** | Intégration météo Home Assistant (stations StatIC & SYNOP) en temps réel avec support HACS | `Python` `Home Assistant` | [Repo](https://github.com/nickdesi/home-assistant-infoclimat) |

---

## 🧭 Ma boucle de construction

```mermaid
flowchart LR
  Terrain[Besoin terrain] --> Data[Open data]
  Data --> Services[API & Services fiables]
  Services --> UI[Interfaces simples]
  UI --> Usage[Usage réel]
  Usage --> Feedback[Retours utilisateurs]
  Feedback --> Terrain
```

- Outils concrets pour les bénévoles, les clubs et les usages locaux
- Intégrations propres autour de données publiques parfois difficiles à exploiter
- Interfaces sobres, rapides et lisibles sur mobile comme sur desktop
- Self-hosted quand ça améliore la maîtrise et la confidentialité

---

## 🧰 Stack du moment

<div align="center">

| Langages | Frameworks & API | Infra & Self-hosted |
|:---:|:---:|:---:|
| <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" /><br /><img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" /> | <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" /><br /><img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" /><br /><img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" /> | <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" /><br /><img src="https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white" /><br /><img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" /><br /><img src="https://img.shields.io/badge/Home%20Assistant-41BDF5?style=for-the-badge&logo=home-assistant&logoColor=white" /> |

</div>

---

## 📊 Stats

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=nickdesi&theme=tokyonight" alt="Profile details" />

<br />

<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=nickdesi&theme=tokyonight" alt="Repos per language" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=nickdesi&theme=tokyonight" alt="Commit language" />

<br /><br />

<img src="https://streak-stats.demolab.com?user=nickdesi&theme=tokyonight&hide_border=true&date_format=j%20M%5B%20Y%5D&ring=E57000&fire=E57000&currStreakLabel=007ACC" alt="GitHub streak" />

</div>

---

<div align="center">

### Open data utile. Infra maîtrisée.

*Construit depuis Clermont-Ferrand, avec du café et quelques vrais problèmes à résoudre.*

<br />

<a href="https://desimone.fr"><img src="https://img.shields.io/badge/desimone.fr-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="desimone.fr" /></a>
<a href="https://ffbb-api.desimone.fr"><img src="https://img.shields.io/badge/API%20FFBB-3776AB?style=for-the-badge&logo=fastapi&logoColor=white" alt="API FFBB" /></a>
<a href="https://gerzatlive.desimone.fr"><img src="https://img.shields.io/badge/Gerzat%20Live-007ACC?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Gerzat Live" /></a>
<a href="https://scba.desimone.fr"><img src="https://img.shields.io/badge/SCBA%20Bénévolat-10B981?style=for-the-badge&logo=react&logoColor=white" alt="SCBA Bénévolat" /></a>
<a href="https://hoops63.desimone.fr"><img src="https://img.shields.io/badge/Hoops63-E57000?style=for-the-badge&logo=ghost&logoColor=white" alt="Hoops63" /></a>
<a href="https://github.com/sponsors/nickdesi"><img src="https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors" /></a>
<a href="https://ko-fi.com/nickdesi"><img src="https://img.shields.io/badge/Ko--fi-Soutenir-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi" /></a>

<br /><br />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:007ACC,100:E57000&height=120&section=footer" alt="Footer" />

</div>

---

🔒 Une **politique de sécurité** est disponible dans [SECURITY.md](SECURITY.md) : merci d'utiliser une *GitHub Security Advisory* privée pour tout signalement.
