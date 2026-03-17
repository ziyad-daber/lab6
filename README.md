🔐 Lab 6 — Analyse statique d’un APK avec MobSF










📌 Objectif général

Ce laboratoire consiste à analyser un fichier APK avec MobSF dans la machine virtuelle Mobexler.
L’objectif est de suivre une méthodologie structurée afin de produire un mini-rapport d’audit professionnel.

⚙️ Task 1 — Préparation de l’environnement
🎯 Objectif

Mettre en place un environnement de travail propre et organisé.

💡 Pourquoi ?

Assurer la traçabilité

Garantir la reproductibilité

Faciliter la rédaction du rapport

🛠️ Étapes

Démarrer la VM Mobexler et se connecter avec les identifiants fournis.

Créer un dossier de travail :

mkdir -p ~/apk_analysis/$(date +%Y-%m-%d)
cd ~/apk_analysis/$(date +%Y-%m-%d)
📦 Préparation de l’APK
📂 Déplacer l’APK

Copier ou déplacer le fichier APK à analyser dans le dossier courant :

mv ~/Downloads/app-debug.apk ./
🔍 Vérifier l’intégrité

Calculer le hash SHA-256 pour vérifier que le fichier n’a pas été altéré :

sha256sum app-debug.apk > apk_hash.txt
ls -lh app-debug.apk
cat apk_hash.txt
🚀 Task 2 — Lancement de MobSF
🎯 Objectif

Démarrer MobSF pour effectuer l’analyse.

💡 Pourquoi ?

MobSF automatise de nombreux contrôles de sécurité sur les applications mobiles.

▶️ Commande
/Mobsfdocker.sh

📌 Noter la version de MobSF affichée au démarrage.

📊 Task 3 — Import et analyse de l’APK
🎯 Objectif

Soumettre l’APK à MobSF afin de réaliser une analyse statique complète.

💡 Pourquoi ?

L’analyse statique permet d’identifier des vulnérabilités potentielles sans exécuter l’application.

🛠️ Étapes

Cliquer sur Upload & Analyze

Sélectionner l’APK

Lancer l’analyse

⏱️ Informations à relever

Heure de début

Heure de fin

Score de sécurité

📜 Task 4 — Analyse du manifeste et des permissions
🎯 Objectif

Examiner la configuration de l’application.

🔎 Vérifications dans App Information

Nom du package

Version

minSdkVersion

targetSdkVersion

Taille de l’APK

android:debuggable

android:allowBackup

🔐 Analyse des permissions

Dans la section Permissions :

Identifier les permissions sensibles

Évaluer les risques associés

Documenter les permissions dangereuses

📤 Analyse des composants exportés

Identifier les composants exposés

Noter les observations et risques potentiels

🌐 Task 5 — Analyse de la configuration réseau
🎯 Objectif

Vérifier la sécurité des communications réseau de l’application.

⚠️ Une mauvaise configuration réseau peut exposer des données sensibles.

🧩 Task 6 — Analyse du code et des ressources
🎯 Objectif

Identifier les vulnérabilités présentes dans le code et les ressources.

🛠️ Étapes

Ouvrir la section Code Analysis

Examiner les alertes par catégorie

Vérifier les fichiers sensibles dans Files

Documenter les vulnérabilités détectées

📁 Ressources sensibles

Créer un fichier pour consigner les ressources sensibles identifiées.

🛡️ Task 7 — Corrélation avec OWASP MASVS
🎯 Objectif

Associer les vulnérabilités identifiées aux standards OWASP MASVS.

📚 Références

MASVS

MASTG

🔗 Exemples de corrélation

android:debuggable="true" → MASVS-RESILIENCE-1

android:allowBackup="true" → MASVS-STORAGE-1

📝 À documenter

Correspondance entre vulnérabilités et exigences MASVS

Tests complémentaires suggérés via le MASTG

📄 Task 8 — Exportation et analyse du rapport
🎯 Objectif

Exporter le rapport généré par MobSF et en extraire les éléments essentiels.

🛠️ Étapes

Télécharger le rapport complet depuis MobSF

Examiner les résultats

Identifier les vulnérabilités critiques

📌 À retenir

Top vulnérabilités

Points sensibles

Résumé des constats importants

📝 Task 9 — Rédaction du mini-rapport d’audit
🎯 Objectif

Produire un rapport clair et structuré.

📚 Structure recommandée

Introduction

Méthodologie

Résultats

Analyse des risques

Recommandations


👨‍💻 Auteur

Nom : Daber Ziyad

Projet : Analyse de sécurité mobile

📌 Remarques

Analyse réalisée dans un cadre pédagogique

Ne pas analyser des applications sans autorisation