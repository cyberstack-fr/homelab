# Attaques sur bornes de recharge VE

Attaques reproduites sur sessions de recharge de véhicules électriques
(jeu de données EPFL) : surcharge, vol d'énergie, fraude de facturation.

Contenu :
- rapport-recherche.pdf — reproduction complète, détection LSTM vs LLM+RAG
- notebook-exploit.pdf — injection de session malveillante et détection descriptive

Constat : le LSTM autoencodeur reconstruit le normal mais rate les attaques ;
la détection enrichie par contexte (LLM+RAG) détecte, précision modeste.
Conforme au protocole de Honnalli & Farooq (2025).
