<div align="center">
  <img src="./icon-192.png" alt="FitForge Logo" width="110" height="110" />

  # 🏋️‍♂️ FitForge — Fitness & Nutrition Tracker (PWA)

  **Application Web Progressive (PWA) hors-ligne pour le suivi d'entraînements, la gestion nutritionnelle et la synchronisation cloud temps réel.**

  ![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
  ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
  ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
  ![Firebase](https://img.shields.io/badge/Firebase-v10_Auth_&_Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
  ![PWA](https://img.shields.io/badge/PWA-Offline_First-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)

  [Démo en direct](#-démo-en-direct) • [Fonctionnalités](#-fonctionnalités-clés) • [Architecture & Sécurité](#️-architecture--sécurité) • [Installation](#-installation-et-utilisation)
</div>

---

## 📋 À propos du projet

**FitForge** est une **Progressive Web App (PWA)** moderne, légère et 100% responsive conçue pour aider les utilisateurs à planifier leurs entraînements, suivre leur nutrition (calories et macronutriments) et mesurer leur progression physique.

Développée en **JavaScript pur (Vanilla ES6+)** sans framework lourd, l'application offre une expérience proche du natif sur mobile (iOS/Android) et desktop, avec une persistance hors-ligne avancée et une synchronisation cloud sécurisée via **Firebase v10**.

---

## 🌐 Démo en direct

👉 **[Tester FitForge en ligne](https://khalifachekkouc.github.io/Fit-Forge/)**

---

## 📸 Aperçu de l'interface

> 💡 *Placez vos captures d'écran (`dashboard.png`, `workout.png`, `nutrition.png`) dans le dossier `screenshots/` pour les afficher automatiquement ici.*

| Tableau de bord | Planificateur d'entraînement | Suivi Nutrition & Macros |
| :---: | :---: | :---: |
| <img src="./screenshots/dashboard.png" width="260" alt="Dashboard" /> | <img src="./screenshots/workout.png" width="260" alt="Workout Planner" /> | <img src="./screenshots/nutrition.png" width="260" alt="Nutrition Tracker" /> |

---

## ✨ Fonctionnalités clés

- **⚡ Application PWA Installable :** Installation directe sur iOS, Android et Desktop via `manifest.json`, avec écran de démarrage personnalisé (`splash.png`) et icônes adaptatives.
- **🔄 Support Hors-ligne & Synchronisation (Offline-First) :** Service Worker (`sw.js`) pour le chargement instantané de l'App Shell couplé à **Firestore Offline Persistence**. Les séances et repas enregistrés hors connexion se synchronisent automatiquement dès le retour du réseau.
- **💪 Planificateur d'Entraînements :** Création de programmes personnalisés, suivi en temps réel des exercices, séries, répétitions, charges et temps de repos.
- **🍏 Suivi Nutritionnel :** Journal alimentaire quotidien avec calcul des calories et barres de progression visuelles pour les macronutriments (Protéines, Glucides, Lipides).
- **📊 Analytique & Gamification :** Suivi des objectifs quotidiens, historique des performances et maintien des séries d'activité (streaks) avec retours visuels animés.
- **🌙 Thème Dynamique (Dark / Light Mode) :** Adaptation automatique aux préférences du système grâce aux variables CSS (`CSS Custom Properties`).

---

## 🛡️ Architecture & Sécurité

```text
Fit-Forge/
├── index.html        # Structure sémantique et vues de l'application
├── styling.css       # Design system responsive, thèmes Dark/Light et animations
├── scriptt.js        # Logique métier, gestion d'état et intégration Firebase v10
├── sw.js             # Service Worker (stratégies Cache-First & Network-First)
├── manifest.json     # Configuration Web App Manifest (PWA)
├── splash.png        # Écran de chargement natif
├── icon-180.png      # Icône Apple Touch (iOS)
├── icon-192.png      # Icône PWA standard
├── icon-512.png      # Icône PWA haute résolution
└── screenshots/      # Captures d'écran pour la documentation
```

- **Sécurité des données (Firebase Security Rules) :** Règles d'accès strictes garantissant qu'un utilisateur authentifié ne peut lire et modifier que ses propres documents.
- **Protection des clés API :** Restriction stricte par domaine HTTP référent configurée sur Google Cloud Console afin de prévenir tout abus de quota.
- **Stack Technique :** HTML5, CSS3 (Flexbox / Grid / Custom Properties), Vanilla JavaScript (ES6+), Firebase v10 (Authentication & Cloud Firestore), Service Worker API.

---

## 🚀 Installation et utilisation

Aucune étape de compilation (build) n'est requise.

1. **Cloner le dépôt :**
   ```bash
   git clone https://github.com/Khalifachekkouc/Fit-Forge.git
   cd Fit-Forge
   ```

2. **Démarrer un serveur local** *(indispensable pour l'enregistrement du Service Worker)* :
   - **VS Code :** Clic droit sur `index.html` → *Open with Live Server*.
   - **Node.js :**
     ```bash
     npx serve .
     ```
   - **Python :**
     ```bash
     python3 -m http.server 8000
     ```

3. **Installer en tant que PWA :**
   - **Mobile (iOS / Android) :** Ouvrir dans Safari ou Chrome → *« Ajouter à l'écran d'accueil »*.
   - **Desktop (Chrome / Edge) :** Cliquer sur l'icône d'installation dans la barre d'adresse.

---

## 👤 Auteur

**Khalifa Chekkouch** — Développeur Full-Stack Mobile & Web  
- GitHub : [@Khalifachekkouc](https://github.com/Khalifachekkouc)  
- LinkedIn : [linkedin.com/in/khalifa-chekkouch](https://linkedin.com/in/khalifa-chekkouch)
