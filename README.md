# Guide : Identif' véhicules

## Contenu du dossier

- `index.html` : l'application (ne pas toucher pour ajouter des quiz).
- `quizzes.json` : **tous les quiz**. C'est le seul fichier à modifier pour mettre l'appli à jour.
- `images/` : photos des véhicules (facultatif).

L'appli relit `quizzes.json` à chaque ouverture : dès que le fichier en ligne est modifié, tous ceux qui scannent le QR code voient la nouvelle version. Le QR code, lui, ne change jamais.

## Ajouter ou modifier un quiz

`quizzes.json` contient deux parties.

**1. `vehicules` : la fiche de chaque véhicule**, écrite une seule fois et réutilisée par toutes les questions :

```json
"Leclerc": {
  "nom": "Leclerc",
  "type": "chenilles",
  "visuel": "Chenilles, tourelle anguleuse et compacte, long canon de 120 mm.",
  "wiki": "https://fr.wikipedia.org/wiki/Leclerc_(char)",
  "image": "leclerc.jpg",
  "credit": "Nom de l'auteur, CC BY-SA 4.0 (Wikimedia Commons)",
  "source": "https://commons.wikimedia.org/wiki/File:..."
}
```

La photo (`image`) se dépose dans le dossier `images/`. Le crédit de l'auteur s'affiche sous la photo et le lien Wikipédia après la réponse.

**2. `quiz` : la liste des quiz.** Chaque question indique le véhicule dont on montre la photo (`vehicule`) :

```json
{
  "id": "cav-fr-facile",
  "titre": "Les blindés de la cavalerie française",
  "categorie": "cavalerie", "origine": "france", "niveau": "facile",
  "questions": [
    {"vehicule": "Leclerc", "q": "Quel est ce véhicule ?", "choix": ["Leclerc", "AMX-30", "AMX-10RC", "Jaguar"], "reponse": "Leclerc", "info": "Explication affichée après la réponse."},
    {"type": "ouinon", "vehicule": "Leclerc", "q": "Ce véhicule se déplace-t-il sur roues ?", "reponse": "Non", "info": "Le Leclerc est un char à chenilles."}
  ]
}
```

Règles :

- Facile et moyen : questions d'identification visuelle. Difficile : uniquement l'armement et les capacités.
- `categorie` : `infanterie`, `cavalerie`, `genie`, `artillerie`, `logistique`, `aeronef`, `drone`. `origine` : `france`, `otan`, `chine`, `russie`. `niveau` : `facile`, `moyen`, `difficile`.
- `id` doit être unique (il sert à mémoriser le meilleur score).
- QCM : `reponse` doit être écrite exactement comme l'un des 4 `choix`. Oui/non : ajouter `"type": "ouinon"` et `"reponse": "Oui"` ou `"Non"`.
- Les questions et les choix sont mélangés à chaque partie.
- N'utiliser que des photos libres de droits (Wikimedia Commons) en indiquant l'auteur et la licence. Ne jamais publier de document à diffusion restreinte.
- Après chaque modification, mettre à jour `"version"` et `"miseAJour"` en haut du fichier : ces informations s'affichent en bas de l'appli.
- Attention aux virgules : un fichier JSON mal formé empêche l'appli de se charger.

## Mettre en ligne et créer le QR code (GitHub Pages, gratuit)

1. Créer un compte sur github.com, puis un dépôt **public** (ex. `quiz-vehicules`).
2. Y déposer `index.html`, `quizzes.json` et le dossier `images/` (bouton « Add file » › « Upload files »).
3. Dans le dépôt : Settings › Pages › Source « Deploy from a branch » › branche `main`, dossier `/ (root)` › Save.
4. Après une à deux minutes, l'appli est en ligne à l'adresse `https://VOTRE-NOM.github.io/quiz-vehicules/`.
5. Générer le QR code de cette adresse (Claude peut le faire pour vous, en PNG prêt à imprimer).

Pour mettre à jour : ouvrir `quizzes.json` sur github.com, cliquer sur le crayon, modifier, « Commit changes ». La mise à jour est en ligne en une à deux minutes.
