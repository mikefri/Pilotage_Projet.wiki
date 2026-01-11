### ### ### 🚀 Roadmap & Améliorations Futures
Ce document répertorie les fonctionnalités prévues pour l'évolution de la plateforme de gestion de projet. Elles sont classées par catégories pour faciliter le suivi du développement. Les pastilles vertes indiquent les fonctionnalités déjà déployées.

## 🏗️ 1. Gestion de Projet Avancée
L'objectif est de passer d'une simple liste de tâches à un outil de planification dynamique.

⚪ Gestion des Dépendances : Mise en place de liens logiques entre les tâches. Si la tâche "Fondations" prend du retard, la tâche "Murs" est automatiquement décalée.

⚪ Système de Priorités : Identification visuelle immédiate de l'urgence :

🔴 Critique | 🟠 Moyenne | 🟢 Faible

⚪ Gestion Documentaire : Intégration de Firebase Storage pour joindre des fichiers (PDF, photos de chantier, devis) directement aux tâches.

## 🤝 2. Collaboration & Notifications
Améliorer la communication en temps réel entre les membres de l'équipe.

⚪ Notifications Push : Alertes en cas d'assignation ou de retard de tâche (Web Push API).

🟢 Historique (Logs) : Suivi des modifications : Qui a modifié quoi et quand ?

## 📊 3. Analytics & Reporting (Vue Manager)
Outils d'aide à la décision pour les chefs de projet.

⚪ Tableau de bord de charge : Visualisation de la charge de travail par utilisateur pour éviter le surmenage.

⚪ Exports de Données :

📥 PDF : Pour l'impression du planning Gantt.

📥 Excel/CSV : Pour le traitement comptable ou les rapports officiels.

## 🎨 4. Optimisation UI/UX
Rendre l'interface plus intuitive et moderne.

⚪ Interactivité Gantt : Implémentation du Drag & Drop pour modifier les dates directement sur la timeline.

⚪ Filtres Intelligents : Recherche par membre d'équipe, statut de tâche ou par plage de dates.

⚪ Confort Visuel : Ajout d'un Mode Sombre pour réduire la fatigue oculaire.

## 🛠️ 5. Robustesse Technique & Sécurité
Garantir la fiabilité et l'intégrité des données.

[!IMPORTANT] Mode Hors-ligne (Offline First) Utilisation de enablePersistence de Firebase pour permettre la saisie de données sans réseau.

⚪ Validation des comptes : Vérification systématique des adresses emails à l'inscription.

⚪ Optimisation du Service Worker : Mise en cache plus agressive des actifs statiques.