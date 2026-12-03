# Clinica (`tn.isim.clinica`)

Application Android de gestion de cabinet médical et de prise de rendez-vous, conçue pour fluidifier la coordination entre les patients, le secrétariat/l'administration et le corps médical.

---

## Table des matières

- [Aperçu du projet](#aperçu-du-projet)
- [Fonctionnalités principales](#fonctionnalités-principales)
- [Architecture & Stack technique](#architecture--stack-technique)
- [Organisation du dépôt](#organisation-du-dépôt)
- [Installation et exécution](#installation-et-exécution)
- [Bonnes pratiques & Ergonomie](#bonnes-pratiques--ergonomie)
- [Auteure & Encadrement](#auteure--encadrement)

---

## Aperçu du projet

**Clinica** répond aux besoins quotidiens d'un cabinet médical en centralisant :
- la gestion des dossiers et profils utilisateurs,
- la planification et le suivi des rendez-vous et consultations,
- la lisibilité des informations cliniques et administratives sur mobile.

Le projet a été structuré selon une approche itérative (Agile / Scrum) avec un soin particulier porté à la cohérence de la charte graphique et à l'ergonomie des écrans.

---

## Fonctionnalités principales

- **Gestion des utilisateurs & rôles** : authentification et accès adapté selon le profil (patient, praticien / administration).
- **Prise et gestion de rendez-vous** : création, consultation, modification, annulation et suivi du statut des rendez-vous.
- **Dossiers patients & suivi** : consultation des informations essentielles liées aux patients et à leurs visites.
- **Interface mobile ergonomique** : navigation claire, hiérarchie visuelle soignée et composants adaptés à un usage rapide sur smartphone.

---

## Architecture & Stack technique

- **Plateforme cible** : Android (`tn.isim.clinica`)
- **Langage & UI** : Java / XML (Layouts Android)
- **Outils de développement & versioning** : Android Studio, VS Code, Git & GitHub
- **Conception & documentation** : Modélisation UML, maquettage / charte graphique, rapport technique en LaTeX

> *Note : Adaptez les sections ci-dessus si vous avez intégré un backend distant ou une base locale spécifique (ex. SQLite / Room / API REST).*

---

## Organisation du dépôt

```text
clinica/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/tn/isim/clinica/   # Activités, adaptateurs, modèles et logique métier
│   │   │   ├── res/layout/             # Interfaces XML (écrans et composants)
│   │   │   ├── res/values/             # Couleurs (charte graphique), chaînes et thèmes
│   │   │   └── AndroidManifest.xml     # Déclaration des composants et permissions
│   │   ├── androidTest/                # Tests instrumentés
│   │   └── test/                       # Tests unitaires
│   └── build.gradle                    # Dépendances et configuration du module app
├── build.gradle                        # Configuration globale du projet Gradle
├── .gitignore
└── README.md
