# Retour CrossFit : ton app de suivi (version 4)

Site web installable sur ton téléphone : profil, objectifs, choix du programme, batterie de tests, charges conseillées calculées depuis tes tests, séance du jour, mouvement du mois avec niveaux, chrono, poids et photo en fin de séance, suivi en direct, lexique illustré de 77 mouvements et tutoriels animés.

## Nouveautés de la version 4

- **Quatre modèles de programme** : Retour CrossFit et Open, Prise de masse, Endurance (aérobie), ATHX. L'app en conseille un selon tes objectifs ; tu peux en changer dans Réglages. Tes tests suivent d'un programme à l'autre.
- **Démarrage en 4 étapes** sur l'écran d'accueil : profil, objectifs, programme, tests. Une installation neuve part d'un profil vierge, pour pouvoir la faire tester à d'autres.
- **Objectifs qui changent les séances** : tractions, muscle-up, handstand, foot et mobilité ajoutent un bloc « extra » en fin de séance quand le programme ne les travaille pas déjà ; « 10 km » transforme la séance D en sortie course.
- **Tutoriels animés des 9 mouvements fondamentaux** (onglet Lexique) : le mouvement décomposé en étapes, au ralenti si besoin, avec les points clés et les erreurs fréquentes. Quatre mouvements ajoutés au lexique : overhead squat, push jerk, sumo deadlift high pull, medicine-ball clean.
- **Strict press** ajouté à la batterie de tests (18 tests).

Version 3, pour mémoire : tests de gym, écran « Mes tests », charge conseillée et bouton « Fait comme prévu », garde-fou RPE, mouvement du mois, douleurs à la volée, profil nutrition.

## Contenu du dossier

- `index.html` : toute l'application (programme, lexique, suivi).
- `manifest.webmanifest`, `icons/` : pour l'installer comme une app.
- `sw.js` : pour qu'elle marche même sans réseau à la salle.
- `vercel.json` : réglage pour que les mises à jour arrivent bien.

## Mettre en ligne sur Vercel (2 minutes, sans code)

1. Va sur https://vercel.com/drop
2. Glisse le fichier `retour-crossfit.zip` (ou le dossier) sur la page.
3. Donne un nom au projet (par ex. `retour-crossfit`), puis clique sur **Deploy**.
4. Vercel te donne une adresse du type `retour-crossfit.vercel.app`.

## L'installer sur ton téléphone

- **iPhone** : ouvre l'adresse dans **Safari**, bouton Partager, puis « Sur l'écran d'accueil ».
- **Android** : dans **Chrome**, menu ⋮, puis « Installer l'application ».

Ensuite, ouvre-la toujours depuis l'icône de l'écran d'accueil.

## Tes données

- Tout est enregistré **sur ton téléphone**, sans compte ni mot de passe. Personne d'autre n'y a accès, même avec l'adresse.
- Tes données sont liées à l'adresse du site. Si l'adresse change, l'app repart à vide : fais d'abord **Réglages > Exporter mes données**, puis **Importer une sauvegarde** sur la nouvelle adresse.
- La sauvegarde contient tes séances, tes tests, tes objectifs, tes douleurs, ton profil et tes photos. C'est aussi le fichier à envoyer à ton coach.
- Une sauvegarde faite avec la version 2 ou 3 s'importe dans la version 4 : elle garde ton profil, tes objectifs et le programme Retour CrossFit.

## Mettre à jour l'app plus tard

Avec Vercel Drop, chaque nouveau dépôt crée un nouveau projet, donc une nouvelle adresse. Pour garder la même adresse :
- soit tu exportes tes données, tu déposes la nouvelle version, puis tu importes ta sauvegarde ;
- soit tu mets à jour le même projet en ligne de commande, depuis le dossier : `npx vercel --prod`.

## Réglages par défaut

Semaine de tests à partir du mardi 8 décembre 2026 (S0), puis programme du 14 décembre au 21 mars (S1 à S14). Salle le mardi (A), le jeudi (B) et le vendredi (C), course le samedi (D). Tout se change dans **Réglages > Calendrier** ; tes séances déjà notées sont conservées.

Tes maximums se calculent tout seuls à partir des tests (max estimé = charge × (1 + reps ÷ 30)). Tu peux en corriger un dans **Réglages > Mes tests et mes maximums**.

Les repères de nutrition sont des estimations (formule de Mifflin-St Jeor), à ajuster selon l'évolution de ton poids. Ils ne remplacent pas l'avis d'un médecin ou d'un diététicien.
