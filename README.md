# Vigie Monde

Carte du monde des guerres, tensions et alliances. Une fois en ligne, elle se met à jour toutes les heures à partir de flux de médias français.

| Dossier | Rôle |
|---|---|
| `site/` | la page et ses données (`data.json`) |
| `moteur/` | lecture des flux, analyse, contrôles (`update.py`, `sources.json`) |
| `.github/workflows/maj.yml` | l'automate horaire (copie lisible : `workflow-a-copier.yml`) |

Ouvrir `site/index.html` sur un ordinateur affiche la carte, avec les données figées à leur date de relevé.

## Mise en ligne (gratuite, avec un compte GitHub)

1. Sur github.com, créer un dépôt **public** nommé `vigie-monde`.
2. `Add file` > `Upload files` : glisser les dossiers `site` et `moteur` et le fichier `README.md`, puis `Commit changes`.
3. `Add file` > `Create new file` : nom `.github/workflows/maj.yml`, coller le contenu de `workflow-a-copier.yml`, puis `Commit changes`.
   Contrôle : l'onglet `Actions` affiche « Mise à jour de la carte ».
4. `Settings` > `Pages` > `Source` : choisir **GitHub Actions**.
5. Sur console.mistral.ai, activer l'offre gratuite « Experiment » (téléphone demandé, pas de carte) et créer une clé API.
6. Dans le dépôt : `Settings` > `Secrets and variables` > `Actions` > `New repository secret`, nom `MISTRAL_API_KEY`, valeur : la clé.
7. `Actions` > « Mise à jour de la carte » > `Run workflow`.

### Comment savoir si ça marche

- L'exécution est verte.
- L'étape « Lire l'actualité » liste les flux en `OK` ou `KO` et finit par `Terminé : mode ia`. Viser au moins 7 flux OK sur 10.
- La page `https://VOTRE-COMPTE.github.io/vigie-monde/` affiche « Vérifié il y a … · analyse par IA ».
- Le lendemain, des faits datés du jour apparaissent dans « Fil d'actu ».

Un flux reste `KO` : chercher l'adresse RSS actuelle sur le site du média et la remplacer dans `moteur/sources.json`.
Message « Analyse IA impossible » : vérifier la clé. Si le journal met en cause le modèle ou son quota, créer la variable `IA_MODEL` = `mistral-small-latest` (`Settings` > `Secrets and variables` > `Actions` > `Variables`). En attendant, la carte continue en mode mots-clés.

### Adresse en mr-digital.fr (facultatif)

Chez Hostinger, zone DNS de `mr-digital.fr` : enregistrement `CNAME`, nom `carte`, cible `VOTRE-COMPTE.github.io`.
Puis dans GitHub `Settings` > `Pages` > `Custom domain` : `carte.mr-digital.fr`, et cocher `Enforce HTTPS`.

## Règles appliquées par le moteur

- Créer une situation ou une alliance, ou changer un statut, exige deux origines indépendantes. Les reprises d'une même dépêche AFP comptent pour une.
- Les ajouts de l'IA sont étiquetés sur la carte. Un fait ajouté à une situation existante peut ne reposer que sur un seul média.
- Les situations durables de départ restent affichées. Un événement isolé disparaît après 21 jours sans nouveau fait, une fiche créée par l'IA après 45 jours sans mention.
- Les alliances ne sont jamais retirées automatiquement.
- Sans clé d'IA : seuls les titres correspondant aux mots-clés sont ajoutés, sans nouvelle fiche.

## Corriger à la main

Modifier `site/data.json` sur GitHub ; le moteur repart de ce fichier.
Pour retirer définitivement une fiche, y ajouter `"masquee": true`. Pour effacer un fait faux, supprimer son bloc dans `evenements`.

## À vérifier avant de rendre la page publique

- Les conditions de réutilisation des flux RSS de chaque média : la page affiche leurs titres avec un lien. Certains éditeurs réservent leurs flux à un usage personnel.
- Des mentions légales (éditeur, hébergeur).
- L'offre gratuite de Mistral peut utiliser les requêtes pour l'entraînement.
- GitHub désactive les tâches planifiées d'un dépôt public resté 60 jours sans activité. Si la page affiche « Mise à jour en retard », ouvrir `Actions` et réactiver.
