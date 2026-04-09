<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,15,18,20,25&height=250&section=header&text=SSH%20WebSocket%20Tunnel&fontSize=52&fontAlignY=38&desc=Déploiement%20sur%20Google%20Cloud%20Run&descAlignY=58&descSize=20&animation=fadeIn" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3500&pause=500&color=2E9FFF&center=true&vCenter=true&width=600&lines=⚡+Connexion+sécurisée+et+ultra+rapide;🔒+Tunnel+WebSocket+SSH;☁️+Déploiement+serverless;🌍+Accessible+depuis+n'importe+où" alt="Typing Animation" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Google_Cloud-Cloud_Run-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-Container-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-Proxy-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/WebSocket-Tunnel-010101?style=for-the-badge&logo=socket.io&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" />
  <img src="https://img.shields.io/badge/Status-Actif-success?style=flat-square" />
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" />
  <img src="https://img.shields.io/badge/Platform-Linux%20%7C%20Windows%20%7C%20Android-ff69b4?style=flat-square" />
</p>

<br/>

## 📋 Table des matières

- [🎯 À propos](#-à-propos)
- [✨ Fonctionnalités](#-fonctionnalités)
- [📁 Structure du projet](#-structure-du-projet)
- [🚀 Déploiement rapide](#-déploiement-rapide)
- [🔧 Configuration](#-configuration)
- [🔌 Connexion client](#-connexion-client)
- [⚠️ Limitations](#️-limitations)
- [🔒 Sécurité](#-sécurité)
- [📝 Licence](#-licence)

<br/>

## 🎯 À propos

Ce projet permet de **déployer un tunnel SSH via WebSocket** sur Google Cloud Run, idéal pour :

✅ Contourner les restrictions réseau (firewalls, proxy)  
✅ Établir des connexions sécurisées depuis n'importe où  
✅ Bénéficier de l'infrastructure **serverless** de GCP  
✅ Auto-scaling selon la charge  

<br/>

## ✨ Fonctionnalités

| Catégorie | Fonctionnalités | Statut |
|-----------|-----------------|--------|
| 🚀 **Performance** | Compression automatique, connexions persistantes | ✅ |
| 🔒 **Sécurité** | TLS 1.3, authentification par token, chiffrement SSH | ✅ |
| 🌍 **Compatibilité** | Windows, Linux, macOS, Android, iOS | ✅ |
| 📊 **Monitoring** | Logs temps réel, métriques Cloud Run | ✅ |
| ⚡ **Scalabilité** | Auto-scaling 0→1000 connexions | ✅ |
| 💰 **Coût** | Pay-per-request (gratuit jusqu'à 2M req/mois) | ✅ |

<br/>

## 📁 Structure du projet

<pre>
📦 <strong>ssh-world-solution</strong>
 ┣ 📂 <strong>badvpn-src/</strong>              # Tunnel UDP/TCP BadVPN
 ┃ ┣ 📜 badvpn-tun2socks
 ┃ ┣ 📜 udpgw
 ┃ ┗ 📜 ...
 ┣ 🐳 <strong>Dockerfile</strong>               # Configuration du conteneur
 ┣ 🟢 <strong>proxy3.js</strong>                # Serveur proxy WebSocket
 ┣ ⚙️ <strong>run.sh</strong>                   # Script de démarrage
 ┣ 🔒 <strong>stunnel.conf</strong>             # Configuration TLS/SSL
 ┣ 📖 <strong>README.md</strong>                # Documentation
 ┗ 📄 <strong>LICENSE</strong>                  # MIT License
</pre>

<br/>

## 🚀 Déploiement rapide

### 📦 Prérequis

```bash
# 1. Installer Google Cloud SDK
curl https://sdk.cloud.google.com | bash

# 2. Vérifier l'installation
gcloud --version

# 3. Docker (optionnel)
docker --version
