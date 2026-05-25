# Navigation Drawer Demo — Android

> Application Android démontrant la navigation modulaire avec un Navigation Drawer et la gestion dynamique de fragments dans une seule activité.

![Platform](https://img.shields.io/badge/platform-Android-green)
![Language](https://img.shields.io/badge/language-Java-orange)
![MinSDK](https://img.shields.io/badge/minSdk-24-blue)
![Status](https://img.shields.io/badge/status-Complete-brightgreen)

## Objectif pédagogique

Ce lab introduit les bases de la navigation modulaire sous Android :
- Structure du modèle Navigation Drawer Activity
- Gestion dynamique des fragments via `FragmentManager`
- Transactions de fragments (`replace`, `commit`)
- Personnalisation du menu et des icônes vectorielles

## Démo vidéo



https://github.com/user-attachments/assets/6d7c3547-c61e-4d3d-879a-cfe65880b844



## Fonctionnalités

| Menu item      | Fragment        | Description                        |
|----------------|-----------------|------------------------------------|
| Fragment 1     | BlankFragment   | Fond rose `#F8BBD0`                |
| Fragment 2     | BlankFragment2  | Fond bleu `#3F51B5`                |
| Fragment List  | FragmentList    | Liste de 10 items via ListFragment |

## Architecture
MainActivity
├── DrawerLayout
│   ├── NavigationView (menu latéral)
│   └── FrameLayout (id: contenu)
│       ├── BlankFragment
│       ├── BlankFragment2
│       └── FragmentList

## Stack technique

- Java (pas de Kotlin)
- Android SDK — Min API 24 (Android 7.0)
- AndroidX AppCompat
- Material Components
- FragmentManager (transactions manuelles, sans Navigation Component)

## Lancer le projet

```bash
git clone https://github.com/bgoussama/D-mo-Navigation-Drawer-et-Fragments.git
```

Ouvrir dans Android Studio → Run sur émulateur API 24+



## Structure du projet
app/src/main/
├── java/com/example/navigationdrawerdemo/
│   ├── MainActivity.java
│   ├── BlankFragment.java
│   ├── BlankFragment2.java
│   └── FragmentList.java
└── res/
├── drawable/
│   ├── ic_home.xml
│   ├── ic_dashboard.xml
│   └── ic_list.xml
├── layout/
│   ├── activity_main.xml
│   ├── content_main.xml
│   ├── nav_header_main.xml
│   ├── fragment_blank.xml
│   └── fragment_blank2.xml
└── menu/
└── activity_main_drawer.xml

## Auteur

**Oussama Bagy** — ENSA Marrakech, GCDSTE 2022–2027
