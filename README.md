# Sprint Solo – CA1 Natation

Application web (PWA, utilisable hors ligne) pour chronométrer des sprints de 25 m crawl et compter les coups de bras (CB) de plusieurs nageurs pendant une séance, avec calcul des points, position dans le chemin de progression et export CSV.

- **Onglet Séance** : classes mémorisées (liste d'élèves conservée), un chrono par nageur, saisie des CB, enregistrement et réouverture des séances, finalisation, export CSV.
- **Onglet 10 min** : épreuve de 10 minutes, un appui par aller-retour (50 m) pour chaque élève, chrono commun ou par ligne d'eau, répartition des élèves en lignes, distance, allure et vitesse.
- **Onglet Suivi** : évolution de chaque élève d'une séance à l'autre (10 min : distance ; sprint : meilleur score), fiche détaillée et export CSV.
- **Onglet Barème** : barème et chemin de progression filles, barème et chemin de progression garçons (temps et CB uniquement, sans option de récupération).

## Mise en ligne avec GitHub Pages

1. Créer un dépôt, y déposer tous les fichiers de ce dossier à la racine.
2. Settings → Pages → Source : branche `main`, dossier `/ (root)`.
3. Ouvrir l'adresse `https://<compte>.github.io/<dépôt>/` en HTTPS, puis « Ajouter à l'écran d'accueil ».

Les données restent sur l'appareil (aucune collecte). Pour forcer la mise à jour hors ligne après une modification, changer le numéro de version `CACHE` dans `sw.js`.

© Muriel Barreau, CEDREPS, 2026 – licence CC BY-NC 4.0
