# Rich Display : Affichage enrichi avec Python

L’intégration Rich transforme les réponses JSON de txGPT en un affichage terminal coloré, avec panneaux, tableaux et markdown rendu. C’est optionnel mais recommandé pour une meilleure lisibilité.

## Prérequis
- Python 3.8+ (`sudo apt install python3 python3-pip` sur Kali).
- Bibliothèque Rich : `pip install rich`.
- Script wrapper `txgpt_rich.sh` (inclus dans le repo).

## Installation
1. Clone le repo si pas fait ([[Installation détaillée]]).
2. Installe Rich :
pip install rich

text
3. Rends le wrapper exécutable :
chmod +x txgpt_rich.sh

text

## Utilisation
./txgpt_rich.sh "Ton prompt ici"

text
- **Attendu** : Réponse en panneaux verts (texte), tableaux cyan (data parsée), et message final rouge.

## Personnalisation
- Édite `rich_display.py` pour changer les styles (couleurs, thèmes).
- Ajoute des regex pour extraire plus de données (ex. IPs, ports).

## Troubleshooting
- Pas de couleurs : Vérifie ton terminal (ex. GNOME Terminal).
- Erreur Python : Réinstalle Rich ou vérifie Python (`python3 --version`).

Voir des démos dans [[Exemples]].

---

[[Home]] | [[Installation détaillée]] | [[Commandes avancées]] | [[Exemples]] | [[Roadmap]] | [[FAQ]] | [[Contributing Guide]]
