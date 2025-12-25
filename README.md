# Génération de musique au format ABC avec des Réseaux de Neurones Récurrents (RNN)



## Description du projet

Ce projet vise à générer automatiquement de la musique symbolique au format **ABC** à l’aide de **réseaux de neurones récurrents (RNN)**, en particulier des **LSTM**.  
Le format ABC représente des partitions musicales sous forme textuelle, ce qui permet d’appliquer des techniques de modélisation séquentielle similaires à celles utilisées en traitement du langage naturel.

Le modèle est entraîné sur un corpus de musique traditionnelle irlandaise afin d’apprendre la structure musicale et de produire de nouvelles partitions cohérentes.

---

## Objectifs

- Manipuler des données textuelles séquentielles
- Prétraiter un corpus musical pour un modèle RNN
- Implémenter un modèle LSTM avec PyTorch
- Mettre en place une boucle d’entraînement et de validation
- Générer automatiquement de nouvelles partitions musicales
- Adapter un modèle aux contraintes de ressources matérielles

---

## Dataset

- Nom : Irishman
- Format : JSON
- Champ utilisé : `abc notation`
- Nombre d’exemples :
  - Entraînement : 214 122
  - Validation : 2 162

Chaque entrée correspond à une partition musicale écrite en notation ABC.

---

## Prétraitement des données

Les étapes de prétraitement sont les suivantes :

1. Extraction de l’ensemble des caractères uniques présents dans le dataset  
2. Création des dictionnaires `char2idx` et `idx2char`  
3. Conversion des partitions en séquences d’indices numériques  
4. Padding des séquences pour obtenir une longueur fixe  

- Nombre de caractères uniques : 95  
- Longueur maximale des séquences : 2968 caractères

---

## Création du dataset PyTorch

Un dataset personnalisé est implémenté à partir de `torch.utils.data.Dataset`.

Pour chaque partition :
- Entrée : séquence sans le dernier caractère
- Cible : séquence décalée d’un caractère

Les données sont chargées à l’aide de `DataLoader` pour l’entraînement et la validation.

---

## Architecture du modèle

Le modèle est composé de :

- Une couche d’Embedding
- Une couche LSTM
- Une couche Fully Connected pour la prédiction du caractère suivant

Cette architecture permet d’apprendre les dépendances temporelles longues propres aux partitions musicales.

---

## Entraînement

- Fonction de perte : Cross-Entropy Loss
- Optimisation : Adam
- Suivi des performances :
  - Loss
  - Accuracy
- Visualisation : TensorBoard
- Early stopping pour éviter le surapprentissage

### Résultats obtenus

- Train Loss : 0.1072
- Validation Loss : 0.1081
- Train Accuracy : 0.9654
- Validation Accuracy : 0.9655

Ces résultats indiquent une bonne capacité de généralisation du modèle.

---

## Adaptation aux ressources matérielles

Pour réduire le temps de calcul et la consommation mémoire :

- Utilisation d’environ 20 % du dataset
- Réduction de la taille des embeddings
- Réduction de la dimension cachée du LSTM

Ces ajustements permettent de conserver de bonnes performances malgré des ressources limitées.

---

## Génération de musique

La génération se fait de manière auto-régressive :

1. Une séquence initiale est fournie
2. Le modèle prédit le caractère suivant
3. Le caractère prédit est réinjecté comme entrée
4. Le processus est répété jusqu’à atteindre la longueur souhaitée

- Méthode de décodage : greedy
- Longueur de génération : 100 caractères

---

## Bonus : Augmentation des données

Deux techniques d’augmentation ont été envisagées :

- Transposition des partitions (changement de tonalité)
- Modification rythmique des durées de notes

Ces méthodes permettent d’augmenter la diversité du dataset et d’améliorer la robustesse du modèle.

---

## Conclusion

Ce projet montre que les réseaux LSTM sont capables d’apprendre la structure de la musique symbolique et de générer des partitions cohérentes au format ABC.  
Il constitue une base solide pour des extensions futures telles que l’utilisation de Transformers, de datasets plus larges ou de techniques avancées de génération musicale.

---
