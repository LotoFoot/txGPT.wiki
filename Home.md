# txGPT – Wiki

Bienvenue sur le Wiki officiel de **txGPT**, l’assistant CLI alimenté par l’IA (OpenAI) et pensé pour les workflows de pentest sous Kali Linux.  
Ce Wiki complète le README : il détaille l’installation avancée, les cas d’usage, les réglages, la feuille de route et recueille la FAQ de la communauté.

> ℹ️ Toutes les pages sont en Markdown. N’hésite pas à éditer / améliorer la doc via des Pull Requests ou directement dans le Wiki (droits collaborateur requis).

---

## Sommaire

1. **[Présentation](#pr%C3%A9sentation)**
2. **[Installation rapide](#installation-rapide)**  
3. **[Commandes & options](#commandes--options)**  
4. **[Intégration Rich / Python](#int%C3%A9gration-rich--python)**  
5. **[Exemples de scénarios](#exemples-de-sc%C3%A9narios)**  
6. **[Feuille de route](#feuille-de-route)**  
7. **[FAQ](#faq)**  
8. **[Contribuer](#contribuer)**  
9. **[Licence](#licence)**  

---

## Présentation

`txGPT` est un binaire Go léger qui interroge l’API OpenAI pour générer :

* scripts Bash / PowerShell,
* commandes Nmap, Metasploit, etc.,
* explications techniques (en français ou en anglais),
* JSON structuré pour un post-traitement automatisé,
* affichage enrichi (Rich) via un wrapper Python facultatif.

Le projet est **GPL-3.0** : chacun peut l’utiliser, le modifier et partager ses améliorations, à condition de conserver la même licence.

---

## Installation rapide

Prérequis
sudo apt install golang-go git # Kali / Debian
git clone https://github.com/LotoFoot/txGPT.git
cd txGPT
go build -o txgpt
sudo mv txgpt /usr/local/bin/

Clé API
echo 'export OPENAI_API_KEY="sk-proj-XXXX"' >> ~/.bashrc
source ~/.bashrc

text

👉 Pour l’installation détaillée (Windows, Rich, global install), consulte la page **[[Installation détaillée]]**.

---

## Commandes & options

| Option | Description | Exemple |
|--------|-------------|---------|
| `--lang fr` | Force la réponse en français | `txgpt --lang fr "Explique la pile TCP/IP"` |
| `--role "kali expert"` | Pré-règle le prompt pour un contexte pentest | `txgpt --role "kali expert" "Génère une cheat-sheet nmap"` |
| `--json` | Retourne la réponse + un tableau JSON parsé | `txgpt --json "Scan Nmap ports 80 443"` |
| `--exec` | Demande confirmation avant d’exécuter un script généré | `txgpt --exec "Écris et exécute un script ping sweep"` |

Voir la page **[[Commandes avancées]]** pour la liste complète.

---

## Intégration Rich / Python

`txgpt_rich.sh` + `rich_display.py` permettent un rendu couleur (panneaux, tables).  
Installation :

pip install rich
./txgpt_rich.sh "Génère un scan Nmap"

text

Plus de détails dans **[[Rich Display]]**.

---

## Exemples de scénarios

* **Reconnaissance réseau** : `txgpt "One-liner nmap pour 10.0.0.0/24"`
* **Reverse shell Python** : `txgpt --role "red team" "Reverse shell vers 10.10.10.5:9001"`
* **Cheat-sheet Metasploit** : `txgpt "Guide exploitation ms17_010_eternalblue"`

D’autres cas pratiques sont listés dans **[[Exemples]]**.

---

## Feuille de route

| Version | Fonctionnalité prévue | Statut |
|---------|----------------------|--------|
| 0.4.0   | Complétion de shell (bash/zsh) | En cours |
| 0.5.0   | Support modèles OpenAI GPT-4o | À faire |
| 1.0.0   | Release stable + paquets .deb | Backlog |

Pour proposer une nouvelle fonctionnalité, ouvre une **Issue** ou modifie la page **[[Roadmap]]**.

---

## FAQ

1. **Le binaire ne trouve pas la clé API.**  
   → Vérifie que `OPENAI_API_KEY` est exportée dans ton shell.

2. **Error 401 Unauthorized.**  
   → La clé a expiré ; régénère-la dans ton dashboard OpenAI.

3. **Rich n’affiche pas les couleurs.**  
   → Assure-toi d’avoir `pip install rich` et d’utiliser `txgpt_rich.sh`.

Plus de questions ? Ajoute-les à la page **[[FAQ]]**.

---

## Contribuer

1. Fork du repo, puis :  
git checkout -b feature/ma-feature
git commit -m "Ajout ma feature"
git push origin feature/ma-feature

text
2. Ouvre une Pull Request détaillée (en anglais de préférence).  
3. **Règles de code** : format `go fmt`, commentaires en anglais, tests unitaires si possible.

Consulte **[[Contributing Guide]]** pour la convention de commit et la checklist PR.

---

## Licence

txGPT est distribué sous **GPL-3.0**.  
Voir : [`LICENSE`](../blob/main/LICENSE).

---

> _« Code, share, repeat. » — Lionel Oto_

Pages annexes recommandées
Crée ensuite (via New Page) :

Installation détaillée

Commandes avancées

Rich Display

Exemples

Roadmap

FAQ

Contributing Guide

Chaque page peut reprendre un extrait du README en version longue, des captures d’écran, des GIF… Pense à ajouter une Sidebar (_Sidebar.md) :

text
* [[Home]]
* [[Installation détaillée]]
* [[Commandes avancées]]
* [[Rich Display]]
* [[Exemples]]
* [[Roadmap]]
* [[FAQ]]
* [[Contributing Guide]]
Bonne rédaction !
rabzouz 2025