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
