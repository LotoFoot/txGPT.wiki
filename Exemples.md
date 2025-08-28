# Exemples d’utilisation de txGPT

Voici des cas concrets pour txGPT, avec prompts, outputs attendus et variantes. Testez-les pour voir la génération IA en action !

## Reconnaissance réseau
**Prompt** : `txgpt "One-liner Nmap pour lister les hôtes vivants sur 10.0.0.0/24"`
**Output attendu** : Un script comme `nmap -sn 10.0.0.0/24` + explication.

**Avec JSON** : `txgpt --json "Scan Nmap avec ports 80,443 ouverts"` → JSON parsé avec tableau data.

**Rich** : `./txgpt_rich.sh "Génère un scan Nmap"` → Affichage coloré avec tableau ports.

## Reverse shell
**Prompt** : `txgpt --role "red team" "Reverse shell Python vers 10.10.10.5:9001"`
**Output attendu** : Code Python complet + instructions d'exécution.

## Metasploit
**Prompt** : `txgpt "Guide pas-à-pas pour EternalBlue (ms17_010)"`
**Output attendu** : Étapes détaillées, commandes msfconsole.

Ajoutez vos exemples via PR ! Voir [[Contributing Guide]].

---

[[Home]] | [[Installation détaillée]] | [[Commandes avancées]] | [[Rich Display]] | [[Roadmap]] | [[FAQ]] | [[Contributing Guide]]