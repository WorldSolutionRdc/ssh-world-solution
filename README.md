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

<br/>

🚀 Déploiement rapide

📦 Prérequis

```bash
# 1. Installer Google Cloud SDK
curl https://sdk.cloud.google.com | bash

# 2. Vérifier l'installation
gcloud --version

# 3. Docker (optionnel)
docker --version
```

☁️ Déploiement sur Cloud Run

```bash
# 1️⃣ Cloner le dépôt
git clone https://github.com/WorldSolutionRdc/ssh-world-solution.git
cd ssh-world-solution

# 2️⃣ Authentification GCP
gcloud auth login
gcloud config set project VOTRE_PROJECT_ID

# 3️⃣ Activer les API
gcloud services enable cloudbuild.googleapis.com run.googleapis.com

# 4️⃣ Déployer avec les variables d'environnement ! 🚀
gcloud run deploy ssh-websocket \
  --source . \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --memory 512Mi \
  --cpu 1 \
  --min-instances 0 \
  --max-instances 10 \
  --set-env-vars "DHOST=votre-serveur.com,DPORT=22"
```

🐳 Test local avec Docker

```bash
# Construire l'image
docker build -t ssh-websocket .

# Lancer le conteneur avec les variables
docker run -d -p 8080:8080 \
  -e DHOST=127.0.0.1 \
  -e DPORT=22 \
  --name ssh-tunnel \
  ssh-websocket

# Vérifier les logs
docker logs -f ssh-tunnel
```

<br/>

🔧 Configuration technique

proxy3.js - Bridge WebSocket

```javascript
// Fonctionnement interne
// - Écoute sur le port défini par PORT (défaut: 8080)
// - Reçoit les connexions WebSocket
// - Forward vers DHOST:DPORT (ex: serveur SSH)
// - Skip les premiers paquets (handshake WebSocket)
```

stunnel.conf - TLS Termination

```conf
pid = /var/run/stunnel.pid
cert = /etc/stunnel/stunnel.pem
client = no
foreground = yes

[https]
accept = 443      # Port HTTPS externe
connect = 127.0.0.1:80  # Redirige vers HTTP local
```

run.sh - Orchestration des services

```bash
# tmux session 'a0' → BadVPN UDPGW (port 7300)
# tmux session 'b0' → Dropbear SSH (port 40000)
# Node.js → proxy3.js (WebSocket)
```

Architecture interne

```
                    ┌─────────────────┐
                    │   Cloud Run     │
                    │  (Port 8080)    │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   proxy3.js     │
                    │  (WebSocket)    │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
     ┌────────▼────────┐ ┌───▼────┐ ┌───────▼──────┐
     │   Dropbear      │ │BadVPN  │ │   stunnel    │
     │   (port 40000)  │ │UDPGW   │ │   (443→80)   │
     └────────┬────────┘ └────────┘ └──────────────┘
              │
     ┌────────▼────────┐
     │  SSH Cible      │
     │  (DHOST:DPORT)  │
     └─────────────────┘
```

<br/>

🔌 Connexion client

JavaScript / Node.js

```javascript
const WebSocket = require('ws');
const ws = new WebSocket('wss://VOTRE_URL.cloud.run.app');

ws.on('open', () => {
  console.log('✅ Tunnel SSH établi');
});

ws.on('message', (data) => {
  console.log('Données reçues:', data);
});
```

Ligne de commande (websocat)

```bash
# Installer websocat
cargo install websocat

# Connexion au tunnel
websocat ws://VOTRE_URL.cloud.run.app
```

Python

```python
import websocket
ws = websocket.WebSocket()
ws.connect("wss://VOTRE_URL.cloud.run.app")
ws.send("SSH data")
```

<br/>

⚠️ Limitations Cloud Run

Limite Valeur Contournement
⏱️ Timeout requête 60 min Reconnexion automatique
🔗 Connexions simultanées 1000 Load balancing
💾 Mémoire max 2 GiB Optimisation code
📊 CPU 2 vCPU Multi-instances
📦 Taille déploiement 512 MiB Image optimisée

<br/>

🔒 Sécurité

Bonnes pratiques recommandées

· ✅ Activer l'authentification IAM sur Cloud Run
· ✅ Utiliser un token d'accès pour les connexions
· ✅ Isoler le service dans un VPC dédié
· ✅ Activer les logs d'audit
· ✅ Mettre en place un rate limiting
· ✅ Renouveler régulièrement les certificats TLS

Configuration sécurisée

```bash
# Déploiement avec authentification
gcloud run deploy ssh-websocket \
  --source . \
  --no-allow-unauthenticated \
  --ingress internal-and-cloud-load-balancing
```

<br/>

📈 Monitoring

Accéder aux métriques dans la console GCP :

```bash
# Voir les logs en temps réel
gcloud logging read "resource.type=cloud_run_revision AND resource.labels.service_name=ssh-websocket"

# Métriques Cloud Run
gcloud monitoring metrics list --filter="metric.type=run.googleapis.com"
```

<br/>

🤝 Contribution

Les contributions sont les bienvenues !

1. Fork le projet
2. Crée ta branche (git checkout -b feature/AmazingFeature)
3. Commit tes changements (git commit -m 'Add AmazingFeature')
4. Push la branche (git push origin feature/AmazingFeature)
5. Ouvre une Pull Request

<br/>

📝 Licence

Distribué sous licence MIT. Voir LICENSE pour plus d'informations.

<br/>

👨‍💻 Auteur

WorldSolutionRdc

· GitHub: @WorldSolutionRdc
· Email: worldsolutiontv@gmail.com

<br/>

🙏 Remerciements

· PANCHO7532 - Proxy Bridge original
· BadVPN - Tunneling UDP/TCP
· stunnel - Couche TLS/SSL
· Dropbear - Serveur SSH léger
· Google Cloud Run - Infrastructure serverless

<br/>

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" />
</p>

<p align="center">
  <b>Développé avec ❤️ par WorldSolutionRdc</b><br/>
  <sub>© 2024 - Tous droits réservés</sub>
</p>
