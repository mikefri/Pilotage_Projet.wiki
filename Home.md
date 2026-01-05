1. Checklist du Formulaire (Champs & Data)
Vérifie que chaque projet possède bien ces informations quand tu l'ouvres :

[ ] ID : Caché, mais présent (gère la liaison avec GitHub).

[ ] Nom du projet : Texte libre (reste lisible dans data.json).

[ ] Responsable : Liste déroulante (doit afficher le nom en clair, pas le code).

[ ] Statut : Liste déroulante (À faire, En cours, Terminé, Bloqué).

[ ] Dates : Sélecteurs de calendrier pour Début et Fin.

[ ] Progression : Champ numérique de 0 à 100.

2. Checklist des Fonctionnalités de l'Interface
[ ] Navigation : Le bouton "👥 Gestion Équipe" bascule bien vers responsables.html.

[ ] Changement de Vue : Les boutons Jour / Semaine / Mois rechargent le graphique instantanément.

[ ] Drag & Drop : Déplacer une barre horizontalement met à jour les dates de début/fin.

[ ] Calcul des Couleurs : Chaque barre a une couleur unique basée sur le nom du responsable (même si le nom est crypté).

[ ] Affichage Planning : Le nom du responsable apparaît en clair entre parenthèses sur la barre du Gantt (ex: Projet A (Frischherz M)).

3. Checklist de la Gestion d'Équipe (responsables.html)
[ ] Ajout : Saisir un nom crée une entrée lisible dans la liste de gestion.

[ ] Cryptage à l'envoi : Vérifier que le nom est transformé en Base64 avant d'être envoyé à GitHub.

[ ] Suppression : Cliquer sur "Supprimer" retire le membre de la liste.

[ ] Liaison : Les nouveaux responsables apparaissent bien décodés dans le menu de index.html.

4. Checklist Sécurité & Camouflage (NOUVEAU)
[ ] Vérification GitHub (data.json) : Le champ "owner" doit ressembler à une suite de caractères (ex: "RnJpc2No...") et non au nom réel.

[ ] Vérification GitHub (responsables.json) : Tous les noms dans ce fichier doivent être illisibles (format Base64).

[ ] Décodage automatique : En ouvrant le formulaire d'édition, le menu "Responsable" sélectionne automatiquement le bon nom (décodé).

[ ] Confirmation de suppression : Une modale apparaît pour confirmer avant de supprimer un projet.

[ ] Indicateur de statut : La pastille "⏳ SYNCHRONISATION" s'affiche lors de l'envoi des données cryptées.

5. Checklist Technique (Fichiers sur GitHub)
Ton dépôt doit contenir ces 4 fichiers, dont les deux derniers contiennent des données camouflées :

[ ] index.html (Le planning avec fonctions enc() et dec())

[ ] responsables.html (La gestion d'équipe avec encodage automatique)

[ ] data.json (Projets : noms en clair, responsables cryptés)

[ ] responsables.json (Liste : tous les noms cryptés)

6. Checklist de la Liste de Tâches (liste_taches.html)
[ ] Liaison Planning : Le bouton "📋 Ouvrir la Liste des Tâches" apparaît bien dans le formulaire d'édition du projet sur index.html.

[ ] Transfert d'ID : En cliquant sur le bouton, l'URL contient bien l'ID du projet (ex: ?id=ID-176...).

[ ] Titre Dynamique : La page affiche bien le nom du projet correspondant en haut de la liste.

[ ] Ajout de Tâche : Saisir une description et choisir un responsable ajoute immédiatement la tâche à la liste.

[ ] Assignation Camouflée : Le nom du responsable de la tâche apparaît en clair sur la page, mais est stocké codé dans le fichier taches.json.

[ ] Statut (Checkbox) : Cocher une tâche la barre visuellement et enregistre son état "Terminé" sur GitHub.

[ ] Filtrage : Les tâches affichées ne concernent que le projet en cours (les tâches des autres projets sont masquées).

[ ] Suppression : Le bouton "×" retire définitivement la tâche après synchronisation.

[ ] Retour : Le bouton "← Retour au Planning" permet de revenir à la vue globale sans erreur.

7. Checklist Technique (Nouveau fichier)
[ ] Fichier Central : Le fichier taches.json a bien été créé sur la racine du dépôt GitHub.

[ ] Structure JSON : Le fichier contient un tableau d'objets [] (même vide au début).

[ ] Persistance : Le statut de sauvegarde "⏳ SYNCHRONISATION" s'active bien lors de chaque action sur les tâches.
