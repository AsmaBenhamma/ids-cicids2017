# Système de détection d'intrusions (IDS) multi-classes sur CIC-IDS2017

Projet de TP — Machine Learning pour la sécurité des réseaux — Sujet 1
Binôme : Benhamma Asma, Bouaifel Lina

## Objectif

Construire et évaluer un IDS qui reconnaît le trafic normal et plusieurs familles d'attaques à partir d'un
échantillon du jeu de données public CIC-IDS2017, puis analyser de façon critique ses performances
(faux positifs, fuite de données, biais du jeu de données).

## Contenu du dépôt

- `projet_ids_cicids2017.ipynb` : le notebook Jupyter, avec le code et tous les résultats affichés.
- `README.md` : cette page.

## Données

Les données ne sont pas dans le dépôt (trop volumineuses). Télécharger CIC-IDS2017 sur le site du
Canadian Institute for Cybersecurity : https://www.unb.ca/cic/datasets/ids-2017.html, version
**MachineLearningCSV** (8 fichiers CSV dont le nom se termine par `pcap_ISCX.csv`).

## Lancer le projet

1. Installer les bibliothèques : `pip install pandas numpy scikit-learn matplotlib jupyter`.
2. Placer les 8 fichiers CSV dans le même dossier que le notebook.
3. Ouvrir le notebook avec Jupyter et exécuter les cellules dans l'ordre.

Le notebook garde 10 % des lignes de chaque fichier (limite de mémoire de l'ordinateur).
Certaines cellules (forêt, boosting, validation croisée) peuvent durer plusieurs minutes.

## Méthode en bref

1. **Échantillon** : 10 % de chaque fichier, soit 283 074 flux.
2. **Nettoyage** : valeurs infinies ou manquantes (296 lignes), doublons (13 687), classes de moins de
   100 flux (Infiltration, Heartbleed), regroupement des 3 attaques Web. Il reste 269 089 flux et 11 classes.
3. **Découpage** : 70 % entraînement, 30 % test, stratifié, avant la sélection de variables.
4. **Sélection de variables** : 30 meilleures variables (ANOVA, `SelectKBest`), calculées sur l'entraînement.
5. **Modèles** : arbre de décision, forêt aléatoire, boosting, avec et sans pondération des classes ;
   validation croisée à 5 plis (F1 macro).
6. **Évaluation orientée sécurité** : précision, rappel, F1, PR-AUC, faux positifs, attaques ratées,
   temps de prédiction.
7. **Vérifications anti-fuite** : lignes jumelles entre entraînement et test, étiquettes mélangées,
   variable dominante seule.

## Résultats principaux (test : 80 727 flux, sans poids de classes)

| Modèle | F1 macro | PR-AUC macro | Faux positifs | Attaques ratées |
|---|---|---|---|---|
| Arbre de décision | 0,9119 | 0,856 | 152 (0,23 %) | 254 (1,74 %) |
| **Forêt aléatoire** | **0,9146** | **0,918** | **116 (0,18 %)** | **244 (1,68 %)** |
| Boosting | 0,7539 | 0,674 | 362 (0,55 %) | 422 (2,90 %) |

- La pondération des classes multiplie par environ 25 les fausses alertes de la forêt (2 886 contre 116).
- Bot, Web Attack et SSH-Patator restent difficiles à détecter (rappel de 43 % à 75 %).
- Les vérifications anti-fuite n'ont pas révélé de fuite de données.

## Limites

Jeu de données de laboratoire, découpage aléatoire (optimiste), échantillon à 10 %, boosting non réglé,
détection limitée aux attaques connues. Détails dans le rapport.

## Sources

- I. Sharafaldin, A. H. Lashkari, A. A. Ghorbani, « Toward Generating a New Intrusion Detection Dataset and
  Intrusion Traffic Characterization », ICISSP, 2018.
- G. Engelen, V. Rimmer, W. Joosen, « Troubleshooting an Intrusion Detection Dataset: the CICIDS2017 Case
  Study », IEEE Security and Privacy Workshops (SPW), 2021.
- Documentation scikit-learn : https://scikit-learn.org
- La structure du code et la rédaction ont été réalisées avec l'aide d'un assistant IA (Claude, Anthropic),
  puis relues, exécutées et vérifiées par le binôme.

