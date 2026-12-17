# Guide : Identif' véhicules

## Contenu du dossier

- `index.html` : l'application (ne pas toucher pour ajouter des quiz).
- `quizzes.json` : **tous les quiz**. C'est le seul fichier à modifier pour mettre l'appli à jour.
- `images/` : photos des véhicules (facultatif).

L'appli relit `quizzes.json` à chaque ouverture : dès que le fichier en ligne est modifié, tous ceux qui scannent le QR code voient la nouvelle version. Le QR code, lui, ne change jamais.

## Ajouter ou modifier un quiz

Chaque quiz dans `quizzes.json` ressemble à ceci :

```json
{
  "id": "inf-fr-moyen",
  "titre": "Infanterie française : niveau 2",
  "categorie": "infanterie",
  "origine": "france",
  "niveau": "moyen",
  "questions": [
    {
      "q": "Texte de la question",
      "image": "vbci.jpg",
      "choix": ["VBCI", "VAB", "Griffon", "AMX-10P"],
      "reponse": "VBCI",
      "info": "Explication affichée après la réponse."
    }
  ]
}
```

### Question oui/non

Ajoutez `"type": "ouinon"` ; les boutons Oui et Non s'affichent automatiquement, pas besoin de `choix` :

```json
{"type": "ouinon", "q": "Le VBCI est-il un véhicule à chenilles ?", "image": "", "reponse": "Non", "info": "Le VBCI est un 8x8 à roues."}
```

Un même quiz peut mélanger questions QCM et questions oui/non.

Valeurs autorisées :

- `categorie` : `infanterie`, `cavalerie`, `genie`, `artillerie`, `logistique`, `aeronef`, `drone`
- `origine` : `france`, `otan`, `chine`, `russie`
- `niveau` : `facile`, `moyen`, `difficile`

Règles :

- `id` doit être unique (il sert à mémoriser le meilleur score).
- `reponse` doit être écrite **exactement** comme l'un des `choix`.
- Les choix et les questions sont mélangés automatiquement à chaque partie.
- `image` est facultatif : mettre le nom d'un fichier déposé dans `images/`, ou `""` pour une question sans photo. Utilisez des photos dont vous avez les droits (photos personnelles, sites de la Défense ou Wikimedia Commons en respectant la licence).
- Après chaque modification, mettez à jour `"version"` et `"miseAJour"` en haut du fichier : ils s'affichent en bas de l'appli, ce qui permet de vérifier que la mise à jour est bien en ligne.
- Attention aux virgules entre les blocs : un fichier JSON mal formé empêche l'appli de charger. Vous pouvez le vérifier sur un validateur JSON avant de l'envoyer.

## Mettre en ligne et créer le QR code (GitHub Pages, gratuit)

1. Créer un compte sur github.com, puis un dépôt **public** (ex. `quiz-vehicules`).
2. Y déposer `index.html`, `quizzes.json` et le dossier `images/` (bouton « Add file » › « Upload files »).
3. Dans le dépôt : Settings › Pages › Source « Deploy from a branch » › branche `main`, dossier `/ (root)` › Save.
4. Après une à deux minutes, l'appli est en ligne à l'adresse `https://VOTRE-NOM.github.io/quiz-vehicules/`.
5. Générer le QR code de cette adresse (Claude peut le faire pour vous, en PNG prêt à imprimer).

Pour mettre à jour : ouvrir `quizzes.json` sur github.com, cliquer sur le crayon, modifier, « Commit changes ». La mise à jour est en ligne en une à deux minutes.
