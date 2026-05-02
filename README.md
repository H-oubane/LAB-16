# LAB 16 : ServiceChronometreJava --Maîtriser les Services dans une Application Android

## Informations générales

Nom du projet : ServiceChronometreJava  
Langage : Java  
Minimum SDK : API 24  
Testé sur : téléphone android , émmulateur 

---

## Objectifs

Ce laboratoire consiste à créer une application chronomètre en Java qui tourne en arrière-plan grâce à un Foreground Service. L'objectif principal est de comprendre le cycle de vie des Services Android et la communication entre un Service et une Activity via le pattern Bound Service.

---

## Architecture du projet
ServiceChronometreJava/

├── java/com/example/servicechronometrejava/

        ├── MainActivity.java

        └── ChronometreService.java

├── res/layout/

        └── activity_main.xml

└── AndroidManifest.xml

---

## Description des composants

**ChronometreService** est le coeur de l'application. Il démarre en mode Foreground pour éviter d'être tué par le système, affiche une notification persistante qui se met à jour chaque seconde, et expose une méthode publique getTempsFormate() que l'Activity peut appeler via le Binder.

**MainActivity** se connecte au service via un ServiceConnection. Un Handler tourne sur le main thread et appelle getTempsFormate() toutes les secondes pour mettre à jour le TextView. Quand l'utilisateur quitte l'app et revient, le bind se refait automatiquement via onStart() et le chronomètre reprend là où il en était.

---

## Permissions

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
<uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC"/>
```

---

## Resultats de test

| Action | Resultat |
|---|---|
| Clic DEMARRER | Service demarre, notification apparait, TextView s'incremente |
| Quitter l'app | Service continue en arriere-plan |
| Revenir dans l'app | TextView reprend le temps exact |
| Clic ARRETER | Service stoppe, notification disparait, TextView a 00:00 |


## capture video

https://github.com/user-attachments/assets/19dec8e6-e5a2-411f-a8d2-a18a22007cb1

---
## Auteur
**H-oubane**
