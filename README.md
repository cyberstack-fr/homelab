# Home Lab — Cyberstack

Atelier d'infrastructure et d'expérimentation cyber.

## Pourquoi ce lab

Pour documenter un socle technique maîtrisé de bout en bout :
configurations réelles, choix commentés, et retours
d'expérience reproductibles.

## Contenu
- `writeups/` — retours d'expérience.

### Cryptographie post-quantique

- [Informatique quantique : du qubit à l'apprentissage](writeups/quantique-404/) —
  Série complète : fondamentaux quantiques (portes, mesure, intrication),
  implémentation de l'algorithme de Shor (factorisation RSA : QFT, extraction
  de période), optimisation d'états (fidélité 100 % en 3 portes sur 5), et
  entraînement d'un classifieur quantique (QML) jusqu'à 100 % de précision.
  Sans données ni cibles réelles.

- [Cryptographie et apprentissage quantiques](writeups/quantique-404/) —
  Implémentation de l'algorithme de Shor (factorisation RSA complète : QFT,
  exponentiation modulaire, extraction de période), optimisation d'états
  quantiques (fidélité cible atteinte en 3 portes sur 5 autorisées), et
  entraînement d'un classifieur d'apprentissage machine quantique (QML) sur
  circuit photonique jusqu'à 100 % de précision. Sans données ni cibles réelles.

- [Informatique quantique : du qubit à l'apprentissage](writeups/quantique-404/) —
  Série complète : fondamentaux quantiques (portes, mesure, intrication),
  téléportation quantique d'un état (protocole à paire intriquée), implémentation
  de l'algorithme de Shor (factorisation RSA : QFT, extraction de période),
  optimisation d'états (fidélité 100 % en 3 portes sur 5), et entraînement d'un
  classifieur quantique (QML) jusqu'à 100 % de précision. Sans données ni cibles réelles.

- [Factorisation RSA par l'algorithme de Shor](writeups/shor-rsa/) —
  Implémentation complète de l'algorithme quantique de Shor (QFT, exponentiation
  modulaire) aboutissant au déchiffrement d'un message RSA. Sans données ni cibles réelles.
  
- [Cryptographie quantique](writeups/quantique-404/) —
  Implémentation de l'algorithme de Shor (factorisation RSA complète : QFT,
  exponentiation modulaire, extraction de période) et optimisation d'états
  quantiques (fidélité cible atteinte en 3 portes sur 5 autorisées). Sans
  données ni cibles réelles.
  
- [QKD : distribution quantique de clés](writeups/qkd-cyberq/) —
  Simulations complètes du protocole BB84 : construction de clé partagée,
  détection d'interception (Eve) par le QBER, correction d'erreurs Cascade,
  amplification de confidentialité, et simulation à l'échelle (10 000 bits).
  Sans données ni cibles réelles.

- [QKD : distribution quantique de clés](writeups/qkd-cyberq/) —
  Simulations complètes du protocole BB84 : construction de clé partagée,
  détection d'interception par le QBER, correction d'erreurs Cascade,
  amplification de confidentialité, attaques contre BB84 (Intercept-Resend,
  Photon Number Splitting, Trojan Horse) et leurs contre-mesures.
  Sans données ni cibles réelles.


### Offensive IA
- Attaques EV (rapport + notebook), injection de séquences dans le système d'une borne de recharge. 


## Voir aussi

- [Solutions-ia](https://github.com/cyberstack-fr/solutions-ia.git) — Systèmes d'IA d'entreprise proposés par Cyberstack.
- [Cyberstack](https://www.cyberstack.fr) — Conseil cyber et IA pour TPE/PME.

## Avertissement

Contenu volontairement sanitized : aucune IP réelle, aucun secret,
aucune configuration de production. Tout ce qui est publié est
pédagogique et reproductible dans un cadre légal (labs et plateformes dédiées).
