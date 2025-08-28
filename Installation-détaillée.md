# Installation détaillée de txGPT

Ce guide étend le README pour une installation pas-à-pas sur Kali Linux, Linux, macOS et Windows. txGPT est un binaire Go léger – pas besoin de dépendances lourdes, sauf pour l’affichage Rich optionnel.

## Prérequis généraux
- **Go** : Version ≥1.22 ([Télécharger](https://go.dev/dl/)).
- **Git** : Pour cloner le repo (`sudo apt install git` sur Kali/Debian).
- **Clé OpenAI** : Créez-en une gratuite sur [platform.openai.com/account/api-keys](https://platform.openai.com/account/api-keys) (limite d’usage gratuite).
- **Optionnel** : Python 3 + Rich pour l’affichage enrichi (`sudo apt install python3 python3-pip ; pip install rich`).

**Conseil** : Utilisez un venv Python pour éviter conflits : `python3 -m venv venv ; source venv/bin/activate`.

## Étape 1 : Cloner le repo
git clone https://github.com/LotoFoot/txGPT.git
cd txGPT

text

## Étape 2 : Compiler le binaire
go mod tidy # Télécharge les dépendances Go
go build -o txgpt # Linux / macOS

OU sur Windows : go build -o txgpt.exe
text

- Si erreur "go: not found" : Installez Go via `sudo apt install golang-go` (Kali) ou téléchargement manuel.

## Étape 3 : Installation globale (recommandé sur Unix)
sudo mv txgpt /usr/local/bin/
sudo chmod +x /usr/local/bin/txgpt

text
- Test : `txgpt --help` (doit afficher les options).

## Étape 4 : Configurer la clé API
- **Unix/Linux** :
echo 'export OPENAI_API_KEY="sk-proj-XXXXXXXXXXXX"' >> ~/.bashrc
source ~/.bashrc

text
- **Windows PowerShell** :
$env:OPENAI_API_KEY = "sk-proj-XXXXXXXXXXXX"

Permanent : Ajoutez à $PROFILE (notepad $PROFILE)
text

Vérifiez : `echo $OPENAI_API_KEY` (doit afficher ta clé).

## Étape 5 : Affichage Rich optionnel
- Installez Rich :
pip install rich

text
- Testez le wrapper :
chmod +x txgpt_rich.sh
./txgpt_rich.sh "Test prompt"

text
- Troubleshooting : Si pas de couleurs, vérifiez votre terminal (ex. GNOME Terminal supporte bien Rich).

## Post-installation
- Mettez à jour txGPT : `git pull origin main ; go build -o txgpt`.
- Voir [[Commandes avancées]] pour les options.

Pour plus de troubleshooting, consultez [[FAQ]].

---

[[Home]] | [[Commandes avancées]] | [[Rich Display]] | [[Exemples]] | [[Roadmap]] | [[FAQ]] | [[Contributing Guide]]