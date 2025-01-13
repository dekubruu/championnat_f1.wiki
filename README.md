# Guide : Installation d'Ubuntu via WSL et Accès au Répertoire du Projet

Ce guide vous explique comment installer Ubuntu via Windows Subsystem for Linux (WSL) et accéder au répertoire de votre projet sous un environnement Linux.

---

## Étape 1 : Activer WSL sur Windows

1. Ouvrez PowerShell en mode administrateur.
2. Exécutez la commande suivante pour activer WSL :
   ```bash
   wsl --install

## Etape 2 

1. Lancer Ubuntu
2. cd /mnt/c/Users/aktem/PycharmProjects/championnat_f1
3. Compiler et executer le projet : 
    - sudo apt update
    - sudo apt install build-essential
4. make
5. ./main