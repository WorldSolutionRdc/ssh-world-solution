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
- [⚙️ Variables d'environnement](#️-variables-denvironnement)
- [🚀 Déploiement rapide](#-déploiement-rapide)
- [🔧 Configuration technique](#-configuration-technique)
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

### 🔧 Comment ça fonctionne ?


<br/>

## ✨ Fonctionnalités

| Catégorie | Fonctionnalités | Statut |
|-----------|-----------------|--------|
| 🚀 **Performance** | BadVPN UDPGW, connexions persistantes | ✅ |
| 🔒 **Sécurité** | Stunnel (TLS), Dropbear SSH | ✅ |
| 🌍 **Compatibilité** | Windows, Linux, macOS, Android, iOS | ✅ |
| 📊 **Monitoring** | Logs temps réel, métriques Cloud Run | ✅ |
| ⚡ **Scalabilité** | Auto-scaling 0→1000 connexions | ✅ |
| 💰 **Coût** | Pay-per-request (gratuit jusqu'à 2M req/mois) | ✅ |

<br/>

## 📁 Structure du projet

<pre>
📦 <strong>ssh-world-solution</strong>
 ┣ 📂 <strong>badvpn-src/</strong>              # Sources BadVPN (compilées dans Docker)
 ┃ ┣ 📜 CMakeLists.txt
 ┃ ┗ 📂 ... (UDPGW, Tun2Socks)
 ┣ 🐳 <strong>Dockerfile</strong>               # Configuration Alpine + compilation
 ┣ 🟢 <strong>proxy3.js</strong>                # Proxy WebSocket (bridge HTTP→SSH)
 ┣ ⚙️ <strong>run.sh</strong>                   # Script de démarrage (tmux + services)
 ┣ 🔒 <strong>stunnel.conf</strong>             # Configuration TLS/SSL (port 443→80)
 ┣ 📖 <strong>README.md</strong>                # Documentation
 ┗ 📄 <strong>LICENSE</strong>                  # MIT License
</pre>

<br/>

## ⚙️ Variables d'environnement

| Variable | Description | Valeur par défaut | Obligatoire |
|----------|-------------|-------------------|-------------|
| **`DHOST`** | **Adresse du serveur SSH cible** | 127.0.0.1 | ✅ **OUI** |
| **`DPORT`** | **Port SSH du serveur cible** | 40000 | ✅ **OUI** |
| `PORT` | Port d'écoute du proxy WebSocket | 8080 | ❌ |
| `PACKSKIP` | Nombre de paquets à ignorer au début | 1 | ❌ |

### 📝 Exemple de configuration

```bash
# Pour se connecter à un serveur SSH externe
export DHOST=mon-serveur.com
export DPORT=22

# Ou pour un serveur local
export DHOST=127.0.0.1
export DPORT=22
