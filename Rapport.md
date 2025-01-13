# Rapport du Projet : Simulation de Championnat de Formule 1

Fait par AKTAMIROV Khasan
---

## Introduction

Ce projet consiste à développer un programme en langage C permettant de simuler un championnat de Formule 1. Le programme prend en charge plusieurs phases du championnat : essais libres, qualifications et course principale. Chaque session est simulée avec des résultats aléatoires pour les différents pilotes, et les résultats finaux sont enregistrés dans des fichiers texte pour conserver une trace des performances.

---

## Organisation du code

Le code a été organisé en plusieurs modules afin de respecter les bonnes pratiques de programmation modulaire. Chaque module représente une partie spécifique de la simulation :

1. **`voiture.c` / `voiture.h`**  
   Ce module contient la définition de la structure `Voiture` ainsi que les fonctions associées, telles que l'initialisation des pilotes et la génération de temps aléatoires par secteur.

2. **`essais.c` / `essais.h`**  
   Ce module gère la simulation des trois séances d’essais libres (P1, P2 et P3). Chaque séance permet à chaque pilote d'effectuer plusieurs tours et de conserver son meilleur temps.

3. **`qualifications.c` / `qualifications.h`**  
   Ce module gère les trois phases de qualifications (Q1, Q2 et Q3). Chaque phase élimine les pilotes les plus lents selon les règles standards de la Formule 1 :
   - **Q1** : Élimine les 5 dernières voitures (places 16 à 20 sur la grille).  
   - **Q2** : Élimine les 5 suivantes (places 11 à 15 sur la grille).  
   - **Q3** : Classe les 10 voitures restantes pour établir les premières places sur la grille.

4. **`course.c` / `course.h`**  
   Ce module simule la course principale sur un nombre prédéfini de tours. Les performances des pilotes sont enregistrées à chaque tour et les résultats finaux sont classés.

5. **`session.c` / `session.h`**  
   Ce module contient des fonctions utilitaires, telles que la sauvegarde des résultats dans un fichier et l'affichage des meilleurs temps par secteur.

6. **`main.c`**  
   Ce fichier contient le programme principal. Il propose un menu interactif permettant à l'utilisateur de lancer les différentes phases du championnat (essais, qualifications, course) et d’afficher les résultats finaux.

---

## Fonctionnalités implémentées

- **Simulation aléatoire des temps**  
  À chaque tour, un temps aléatoire est généré pour les trois secteurs de chaque pilote, avec une probabilité d’abandon ou de passage aux stands.
  
- **Affichage des résultats**  
  Les résultats des différentes sessions sont affichés directement dans le terminal et enregistrés dans des fichiers texte. Les fichiers sont organisés dans un dossier `data/`.

- **Calcul des meilleurs temps**  
  À la fin de chaque session, le programme calcule et affiche :
  - Le meilleur tour global.
  - Les meilleurs temps pour chaque secteur (S1, S2, S3).
  
- **Gestion des phases de qualifications**  
  Les qualifications suivent précisément le format requis :
  - Chaque phase élimine les pilotes les plus lents.
  - Les résultats sont sauvegardés après chaque phase.
  
- **Classement final et attribution des points**  
  Après la course, un classement final est établi et des points sont attribués aux 10 premiers pilotes selon le barème standard de la FIA (25, 18, 15, 12, 10, 8, 6, 4, 2, 1).

---

## Exemple d’exécution

Voici un exemple de menu principal affiché lors de l'exécution du programme :

```text
=== Menu Principal ===
1. Lancer les essais libres P1
2. Lancer les essais libres P2
3. Lancer les essais libres P3
4. Lancer les qualifications
5. Lancer la course principale
6. Afficher les résultats finaux
7. Quitter
Entrez votre choix :
