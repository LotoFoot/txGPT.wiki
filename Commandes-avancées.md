# Commandes avancées de txGPT

txGPT est flexible avec de nombreuses options pour personnaliser les réponses. Voici la liste complète des flags, avec syntaxe et exemples. Utilisez `txgpt --help` pour l’aide en ligne.

## Syntaxe générale
txgpt [flags] "Votre prompt ici"

OU sans prompt pour mode interactif
txgpt

text

## Flags principaux
| Flag | Description | Exemple |
|------|-------------|---------|
| `--lang <langue>` | Définit la langue de sortie (fr/en) | `txgpt --lang fr "Explique TCP/IP"` |
| `--role "<rôle>"` | Pré-règle le contexte IA (ex. "kali expert", "red team") | `txgpt --role "kali expert" "Génère cheat-sheet Nmap"` |
| `--json` | Retourne un JSON structuré (response + data parsée) | `txgpt --json "Scan ports 80,443"` |
| `--exec` | Demande confirmation avant d’exécuter le code généré | `txgpt --exec "Script ping sweep"` |
| `--stream` | Affiche la réponse en streaming (progressif) | `txgpt --stream "Longue explication"` |

## Flags avancés
- `--model <modèle>` : Choisit le modèle OpenAI (ex. gpt-4o, gpt-3.5-turbo).
- `--max-tokens <nombre>` : Limite la longueur de réponse (défaut : 1000).
- `--temperature <valeur>` : Contrôle la créativité (0.0 = déterministe, 1.0 = créatif).

## Mode interactif
Lance `txgpt` sans args pour un REPL : pose des questions successives, quitte avec Ctrl+C.

## Wrapper Rich
Pour un affichage enrichi, utilise [[Rich Display]] avec `txgpt_rich.sh`.

Pour des exemples, voir [[Exemples]].

---

[[Home]] | [[Installation détaillée]] | [[Rich Display]] | [[Exemples]] | [[Roadmap]] | [[FAQ]] | [[Contributing Guide]]