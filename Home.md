# txGPT – Wiki

Bienvenue sur le Wiki officiel de **txGPT**, l'assistant IA (OpenAI) pensé pour les workflows de pentest sous Kali Linux.  
Ce Wiki complète le README : installation avancée, cas d'usage, réglages, feuille de route et FAQ.

> ℹ️ Toutes les pages sont en Markdown. N'hésite pas à éditer / améliorer la doc via des Pull Requests ou directement dans le Wiki (droits collaborateur requis).

---

## Sommaire

1. [Présentation](#présentation)
2. [Installation rapide](#installation-rapide)
3. [Commandes & options](#commandes--options)
4. [🌐 txGPT Pro – Interface Web](#-txgpt-pro--interface-web)
5. [🤖 Outils Android](#-outils-android)
6. [Intégration Rich / Python](#intégration-rich--python)
7. [Exemples de scénarios](#exemples-de-scénarios)
8. [Feuille de route](#feuille-de-route)
9. [FAQ](#faq)
10. [Contribuer](#contribuer)
11. [Licence](#licence)

---

## Présentation

`txGPT` est un binaire Go léger qui interroge l'API OpenAI pour générer scripts, commandes et explications techniques, directement depuis le terminal.

**Deux modes d'utilisation :**

- **CLI (Go)** — `txgpt` en ligne de commande, idéal pour les scripts et pipelines shell
- **Web (txgpt-pro.html)** — interface navigateur complète, sans serveur, avec sidebar cybersécurité

**Conçu pour :**
- Pentesters et Red Teamers sous Kali Linux
- Forensics, OSINT, Blue Team
- Développeurs d'exploits et ingénieurs sécurité
- Pentest mobile Android

---

## Installation rapide

### CLI (binaire Go)

```bash
# Cloner le dépôt
git clone https://github.com/LotoFoot/txGPT.git
cd txGPT

# Compiler
go build -o txgpt main.go

# (optionnel) rendre disponible globalement
sudo mv txgpt /usr/local/bin/

# Configurer la clé API
export OPENAI_API_KEY="sk-..."

# Tester
txgpt "liste les 5 commandes nmap les plus utiles en pentest"
```

### Interface Web (txgpt-pro.html)

```bash
# Télécharger la dernière version
wget -O ~/txgpt-pro.html https://raw.githubusercontent.com/LotoFoot/txGPT/main/txgpt-pro.html

# Ouvrir dans le navigateur
firefox ~/txgpt-pro.html
# ou
xdg-open ~/txgpt-pro.html
```

---

## Commandes & options

| Flag | Description | Exemple |
|------|-------------|---------|
| `--lang fr` | Réponses en français | `txgpt --lang fr "explique nmap"` |
| `--lang en` | Réponses en anglais (défaut) | `txgpt --lang en "explain nmap"` |
| `--role` | Définir le rôle de l'assistant | `txgpt --role "expert forensics" "analyse ce log"` |
| `--exec` | Propose l'exécution des commandes générées | `txgpt --exec "scan réseau local"` |
| `--json` | Sortie structurée JSON | `txgpt --json "ports ouverts sur 192.168.1.1"` |
| `--shell` | Mode shell interactif | `txgpt --shell` |
| `--model` | Choisir le modèle OpenAI | `txgpt --model gpt-4o "question"` |

### Rôles disponibles

```bash
txgpt --role "expert Kali Linux et pentester"
txgpt --role "expert Red Team et offensive security"
txgpt --role "expert en forensics Linux et analyse de malwares"
txgpt --role "expert OSINT et renseignement"
txgpt --role "expert en cybersécurité défensive et Blue Team"
txgpt --role "expert en développement d'exploits et reverse engineering"
txgpt --role "expert en développement web sécurisé"
```

---

## 🌐 txGPT Pro – Interface Web

**`txgpt-pro.html`** est une interface web single-file qui fonctionne directement dans le navigateur sans aucun serveur. Elle connecte l'API OpenAI avec une sidebar de raccourcis orientés cybersécurité.

### Fonctionnalités

- **Mode Chat** et **Mode Shell** (génération de commandes avec blocs cliquables)
- **Streaming** en temps réel des réponses
- **Sidebar** avec outils classés par catégorie
- **Icônes Font Awesome 6** sur tous les boutons pour une UI claire et professionnelle
- **Quick Prompts** pour les questions courantes
- **Export** de session en `.txt`
- **Sélecteur de rôle** (Pentester, Red Team, Forensics, OSINT, Blue Team…)
- **Bilingue** FR / EN

### Sections de la sidebar

| Icône | Section | Outils inclus |
|-------|---------|---------------|
| 🔍 | **Recon** | nmap, whois, theHarvester, shodan, whatweb |
| 🌐 | **Web** | sqlmap, nikto, gobuster, wfuzz, curl |
| 🔐 | **Exploit** | metasploit, searchsploit, hydra, john, hashcat |
| 🕵️ | **Forensics** | volatility, binwalk, strings, wireshark, autopsy |
| 📡 | **Réseau / Pentest** | netcat, tcpdump, aircrack-ng, ettercap |
| 🔎 | **OSINT** | maltego, recon-ng, spiderfoot |
| 📜 | **Scripts** | bash, python exploit, reverse shell |
| 💬 | **Quick Prompts** | OWASP Top 10, Incident Response, etc. |
| 🤖 | **Android** | adb, apktool, jadx, frida, objection, drozer, apksigner, MobSF |

### Nouveautés récentes

- ✅ **Font Awesome 6 Free** — icônes sur tous les boutons sidebar (fa-solid, fa-brands)
- ✅ **Section Android** — 8 outils de pentesting mobile ajoutés

---

## 🤖 Outils Android

La section Android de txGPT Pro couvre le pentesting d'applications mobiles de A à Z.

| Outil | Icône | Description | Prompt généré |
|-------|-------|-------------|---------------|
| `adb` | 📱 | Android Debug Bridge | Commandes adb pour déboguer/accéder au device |
| `apktool` | 📦 | APK decompile/rebuild | Décompiler, modifier, recompiler un APK |
| `jadx` | 📄 | Java decompiler APK | Analyser le code Java/Kotlin d'un APK |
| `frida` | 💉 | Dynamic instrumentation | Script Frida pour hooker une app Android |
| `objection` | 👁️ | Runtime exploration | Bypass SSL pinning & root detection |
| `drozer` | 🐛 | Android security audit | Audit complet de sécurité Android |
| `apksigner` | 🏅 | APK signature check | Vérifier et analyser la signature APK |
| `MobSF` | 🛡️ | Mobile Security Framework | Analyse statique complète APK |

### Workflow type pentesting Android

```bash
# 1. Récupérer l'APK depuis le device
adb pull /data/app/com.target.app/base.apk ./target.apk

# 2. Décompiler avec apktool
apktool d target.apk -o target_decompiled/

# 3. Analyser le code Java avec jadx
jadx -d target_jadx/ target.apk

# 4. Analyse statique automatisée avec MobSF
# (lancer MobSF puis uploader l'APK)

# 5. Instrumentation dynamique avec frida
frida -U -f com.target.app --no-pause -l script.js

# 6. Bypass des protections avec objection
objection -g com.target.app explore
```

---

## Intégration Rich / Python

Pour un affichage amélioré dans le terminal avec couleurs et formatage :

```bash
# Installer Rich
pip install rich --break-system-packages

# Utiliser le wrapper
bash txgpt_rich.sh "scan nmap complet sur 192.168.1.0/24"

# Ou via Python directement
python3 rich_display.py "analyse de ce log d'erreur"
```

### Intégration shell-gpt

```bash
# Installer shell-gpt dans un venv
python3 -m venv ~/sgpt_env
source ~/sgpt_env/bin/activate
pip install shell-gpt

# Générer et exécuter des commandes shell
sgpt --shell "lister tous les ports ouverts sur le réseau local"

# Pipeline sgpt → txgpt pour améliorer du code
sgpt --code "script nmap en python" | txgpt "améliore et commente ce code"
```

---

## Exemples de scénarios

### Pentest réseau

```bash
txgpt --lang fr --role "expert Kali Linux et pentester" \
  "génère un plan de reconnaissance complet pour 192.168.1.0/24"
```

### Analyse de malware

```bash
txgpt --role "expert en forensics Linux et analyse de malwares" \
  "analyse ce binaire suspect : strings, ltrace, strace, analyse comportementale"
```

### Développement d'exploit

```bash
txgpt --role "expert en développement d'exploits et reverse engineering" \
  "explique comment exploiter un buffer overflow classique sur Linux x86-64"
```

### Pentest Android complet

```bash
# Via txgpt-pro.html → Section Android → adb
# Prompt généré automatiquement :
# "Génère les commandes adb pour : [ta cible]"
```

### OSINT

```bash
txgpt --role "expert OSINT et renseignement" \
  "liste les techniques OSINT passives pour investiguer le domaine example.com"
```

---

## Feuille de route

| Statut | Fonctionnalité |
|--------|----------------|
| ✅ Done | CLI Go avec streaming |
| ✅ Done | Rôles multiples + bilingue FR/EN |
| ✅ Done | Interface web txgpt-pro.html |
| ✅ Done | Icônes Font Awesome 6 dans la sidebar |
| ✅ Done | Section Android (adb, apktool, jadx, frida, objection, drozer, apksigner, MobSF) |
| 🔄 En cours | Historique de sessions persistant |
| 🔄 En cours | Thème clair / sombre dans txgpt-pro |
| 📋 Planifié | Support Claude (Anthropic) en plus d'OpenAI |
| 📋 Planifié | Section iOS (ideviceinstaller, objection iOS, frida iOS) |
| 📋 Planifié | Intégration Burp Suite |
| 📋 Planifié | Plugin Kali Linux officiel |

---

## FAQ

**Q : Quelle clé API utiliser ?**  
R : Une clé OpenAI valide commençant par `sk-` ou `sk-proj-`. Créer sur [platform.openai.com](https://platform.openai.com).

**Q : txgpt-pro.html envoie-t-il ma clé API ailleurs ?**  
R : Non. La clé est stockée uniquement en mémoire dans le navigateur et n'est envoyée qu'à `api.openai.com`. Aucun serveur intermédiaire.

**Q : Puis-je utiliser txgpt-pro.html hors ligne ?**  
R : Le fichier HTML fonctionne hors ligne, mais les réponses nécessitent une connexion à l'API OpenAI.

**Q : Les outils Android fonctionnent-ils sur iOS ?**  
R : Non, la section Android est spécifique à Android. Une section iOS (frida, objection iOS) est prévue dans la roadmap.

**Q : Comment changer de modèle OpenAI dans txgpt-pro.html ?**  
R : Le modèle par défaut est `gpt-4o-mini`. Pour changer, modifier la variable `model` dans le `<script>` du fichier HTML.

**Q : txgpt fonctionne-t-il sous Windows ?**  
R : Oui, le binaire Go est multi-plateforme. `txgpt-pro.html` fonctionne aussi sur n'importe quel navigateur Windows.

**Q : Comment contribuer ?**  
R : Voir la section [Contribuer](#contribuer) ci-dessous ou la page [Contributing Guide](Contributing-Guide).

---

## Contribuer

Les contributions sont les bienvenues ! Voici comment participer :

1. **Fork** le dépôt
2. **Crée une branche** : `git checkout -b feature/ma-fonctionnalite`
3. **Commit** tes changements : `git commit -m "Add: ma fonctionnalité"`
4. **Push** : `git push origin feature/ma-fonctionnalite`
5. **Ouvre une Pull Request**

### Idées de contributions

- Nouveaux outils dans la sidebar de txgpt-pro.html
- Traductions (ES, DE, PT…)
- Améliorations de l'UI/UX
- Nouveaux rôles prédéfinis
- Tests et corrections de bugs

---

## Licence

Ce projet est sous licence **MIT**.  
Utilisation libre pour usage personnel, éducatif et professionnel.

---

*Wiki maintenu par [@LotoFoot](https://github.com/LotoFoot) — Dernière mise à jour : avril 2026*
