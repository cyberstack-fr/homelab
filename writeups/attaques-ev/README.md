# Menaces sur bornes de recharge VE

Attaques reproduites sur sessions de recharge de véhicules électriques
(jeu de données EPFL) : surcharge, vol d'énergie, fraude de facturation.

Honnalli & Farooq publient l'hypothèse d'une injection des séquences ordonnées incluant les valeurs d'une session de recharge dans le système des bornes EV. Leur pipeline détecte ces séquences par un LLM +RAG qui classifie normal/anormal, l'analyse s'effectue sans règles prédéfinies ni de réentraînement.

   Leur dataset récupéré, j'ai créé un pipeline similaire et l'ai testé sur 3 LLM, GPT-4.1 a été plus performant que GPT-4.5, le sujet de détection est clos. J'ai trouvé légitime de creuser le sujet de la pure séquence malveillante, avec l'idée de documenter car aucune CVE, pas de 0Day, rien hormis l'article qui sous-entend une surface exposée. Créer cette séquence n'est pas plug&play du fait du comportement qui varie malgré une température stable. Déjà 8 nuits courtes ont passées, il est 3h le reveil sonne à 6h15, énième réglage fin, je lance ma 21e tentative d'injections synthétiques... elle déclenche la surcharge.
   REX : le faible F1-score est attendu vu le volume de normales abyssal, ne pas rater l'anormal nécessite un LSTM autoencoder tolérant aux faux positifs, et cela s'observe en page 2 de mon rapport car l'on voit un taux de 0,00276 % d'étiquettes overcharging, puis 0.0 puis une moyenne de 20.00. La valeur d'un overcharging étant de 1 alors j'arrondis son calcul à 4 décimales, soit : 1 / 36185 = 0.0000276. C'est la preuve qu'une session de surcharge existe dans le dataset enrichi par mon injection, la page 3 fournit le contexte.
   Conserver la posture orientée quête F1-score =1 ne permet pas la détection de l'attaque, laisser la possibilité de survenir est pour ce cas, le bon chemin. Mon exploration relève du domaine de l'agriculture vu que j'ai détecté et recréé l'aiguille enfouie dans des bottes de foin !
   Amis agriculteurs de Détroit - Michigan, honneur à vous.
   
> L’article <      > ma contribution publique <      > Ritesh Honnalli <      > Junaid Farooq <
CodeGen-350M-mono Dataset de borne EPFL PCA + KMeans LSTM autoencoder

Contenu :
- rapport-recherche : reproduction complète, détection LSTM vs LLM+RAG.
- notebook-exploit :injection de session malveillante et détection descriptive.
