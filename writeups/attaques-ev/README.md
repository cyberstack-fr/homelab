# Menaces sur bornes de recharge VE

Attaques reproduites sur sessions de recharge de véhicules électriques
(jeu de données EPFL) : surcharge, vol d'énergie, fraude de facturation.

Honnalli & Farooq publient l'hypothèse d'une injection des séquences ordonnées
d'une session de recharge dans le système des bornes VE. Leur pipeline détecte
ces séquences par un LLM+RAG qui classifie normal/anormal, sans règles
prédéfinies ni réentraînement.

Leur dataset récupéré, j'ai créé un pipeline similaire et l'ai testé sur 3 LLM.
GPT-4.1 s'est montré plus performant que GPT-4.5, le sujet de détection est clos.
J'ai trouvé légitime de creuser le sujet de la pure séquence malveillante, avec
l'idée de le documenter car aucune CVE, pas de 0-day, rien hormis l'article qui
sous-entend une surface exposée. Créer cette séquence n'est pas plug&play : le
comportement varie malgré une température stable. Déjà 8 nuits courtes sont
passées, il est 3h, le réveil sonne à 6h15, énième réglage fin, je lance ma
21e tentative d'injections synthétiques... elle déclenche la surcharge.

REX : le faible F1-score est attendu vu le volume abyssal de sessions normales.
Ne pas rater l'anormal nécessite un LSTM autoencoder tolérant aux faux
positifs, et cela s'observe en page 2 du rapport : un taux de 0,00276 %
d'étiquettes overcharging (0.0 puis une moyenne de 20.00 ; valeur d'un
overcharging = 1, arrondi à 4 décimales : 1 / 36185 = 0.0000276). C'est la
preuve qu'une session de surcharge existe dans le dataset enrichi par mon
injection, la page 3 fournit le contexte.

Viser un F1-score = 1 empêche la détection de l'attaque : laisser la
possibilité aux faux positifs de survenir est, pour ce cas, le bon chemin.
Mon exploration relève du domaine de l'agriculture vu que j'ai détecté et
recréé l'aiguille enfouie dans des bottes de foin !
Amis agriculteurs de Détroit, Michigan, honneur à vous.

## Références
- article-honnalli-farooq.pdf — l'article de référence — Détection LLM+RAG des attaques sur bornes VE
- Dataset : ACN-Data EPFL (borne de recharge), pipeline PCA + KMeans, LSTM autoencoder

## Contenu
- `rapport-recherche.pdf` — reproduction complète, détection LSTM vs LLM+RAG.
- article-honnalli-farooq.pdf — l'article de référence (Honnalli & Farooq).
