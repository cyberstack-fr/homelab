# Home Lab — Cyberstack

Atelier d'infrastructure et d'expérimentation cyber.

## Contenu

- `projects/` — outils réels
- `writeups/` — retours d'expérience
- `configs/` — configurations durcies et annotées

## Write-ups

- [AEGIS - détournement de drone — COMCYBER-26](writeups/aegis/) — protocole MAVLink-like cassé (checksum, rejeu), prise de contrôle du véhicule.
- [ICARE — forensic — COMCYBER-26](writeups/icare/) — reconstruction de chronologie après incident.
- [Contact perdu - RSA cassé — COMCYBER25](writeups/contact-perdu/) — cryptanalyse d'un message chiffré.
- [Quantique 404CTF26 - DGSE](writeups/quantique-404/) — fondamentaux, téléportation, Shor (RSA cassé), optimisation d'états (fidélité 100 % en 3/5 portes), classifieur QML à 100 %.
- [QKD — BB84](writeups/qkd-cyberq/) — distribution quantique de clés : protocole complet, QBER et détection d'interception, correction Cascade, amplification de confidentialité, attaques (PNS, Trojan Horse) et contre-mesures.
- [Attaques EV](writeups/attaques-ev/) — surcharge, vol d'énergie et fraude de facturation sur bornes de recharge VE. Une IA attaque et ses logs, le dataset est enrichi par ses logs,  une autre IA détecte par LSTM vs LLM+RAG.

## Projets

- [Niveau liquide dans récipient](projects/cuve-eau/) — ESP8266 + capteur ultrason étanche : niveau, volume, autonomie et historique visibles sur page web embarquée.

## Voir aussi

- [Solutions IA](https://github.com/cyberstack-fr/solutions-ia) — systèmes d'IA pour TPE/PME
- [Cyberstack](https://www.cyberstack.fr)

## Avertissement

Contenu sanitized : aucune IP réelle, aucun secret, aucune configuration de production. Cadre légal (labs et plateformes dédiées).
