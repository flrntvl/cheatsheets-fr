# Contribuer

Merci de vouloir améliorer ces cheatsheets !

## Ajouter ou corriger un raccourci ou une commande

1. Forkez le dépôt et créez une branche.
2. Modifiez le `README.md` du dossier concerné (`macos/`, `windows/`, `linux/`, `terminal/`, `firefox/`, `reseau/`).
3. Avant de proposer la modification, testez-la : un raccourci sur un vrai clavier AZERTY français, une commande sur le système concerné.
4. Ouvrez une pull request en précisant le système et sa version (ex. macOS 27, Windows 11, Ubuntu 26.04).

## Ajouter une nouvelle fiche

Si votre sujet ne rentre dans aucun dossier existant (par exemple les raccourcis de VS Code), créez une nouvelle fiche :

1. Créez un dossier dont le nom est en minuscules, avec des tirets à la place des espaces (ex. `vscode/`).
2. Ajoutez-y un fichier `README.md` qui commence par un lien `[← Retour au sommaire](../README.md)`.
3. Créez un sous-dossier `images/` contenant un fichier vide `.gitkeep` (git ne suit pas les dossiers vides).
4. **Mettez à jour le `README.md` à la racine du dépôt** : dans le « Sommaire », ajoutez une ligne pour votre fiche dans le tableau « Clavier » ou « Commandes », sinon personne ne la trouvera.

## Style

- Chaque fiche a son propre dossier (`macos/`, `windows/`…), et son contenu s'écrit dans le fichier `README.md` de ce dossier. Si aucun dossier ne convient, créez-en un : voir [Ajouter une nouvelle fiche](#ajouter-une-nouvelle-fiche).
- Dans une fiche « Clavier », les raccourcis vont dans des tableaux à deux colonnes : **Action** | **Raccourci**. Si les raccourcis changent selon l'outil, mettez une colonne par outil (ex. **Action** | **bash** | **zsh** dans la fiche `terminal/`) et marquez d'un ⚠️ les lignes qui diffèrent.
- Dans une fiche « Commandes », les tableaux ont une colonne par système : **Action** | **macOS** | **Windows** | **Linux**. Mettez `—` quand une commande n'existe pas sur un système.
- Les touches vont entre backticks : `` `⌘ ⇧ 4` ``, séparées par une espace.
- Suivez les symboles du tableau « Conventions » du [README](README.md).
- Dans un tableau, échappez la barre verticale : `` `\|` ``.
- Les images d'une fiche vont dans son dossier `images/`, avec un nom en minuscules et des tirets (ex. `macos/images/outil-capture.png`). Insérez-les avec un chemin relatif et un texte alternatif : `![Barre de l'outil de capture](images/outil-capture.png)`.

## Quand une fiche grandit

- **Plus de 6 sections :** ajoutez un sommaire d'une ligne sous le lien « ← Retour au sommaire », avec un lien vers chaque section :

  ```markdown
  [Caractères spéciaux](#caractères-spéciaux) · [Système](#système) · [Finder](#finder)
  ```

  En dessous de 6 sections, pas besoin : GitHub affiche déjà la liste des sections avec le bouton ☰ en haut à droite du fichier.

- **Plus de 20 raccourcis dans une section :** déplacez-la dans une sous-page du même dossier (ex. `macos/finder.md`). Dans le `README.md` de la fiche, gardez les raccourcis essentiels de cette section et ajoutez un lien vers la sous-page. La sous-page commence par un lien `[← Retour à la fiche macOS](README.md)`.

## Messages de commit

Ce dépôt suit les [Conventional Commits](https://www.conventionalcommits.org/fr/v1.0.0/). Le type s'écrit en anglais, la description en français.

```
<type>(<scope>): <description>
```

| Type | Usage | Exemple |
| --- | --- | --- |
| `feat` | nouvelle fiche ou nouvelle section | `feat(vscode): ajoute la fiche VS Code` |
| `fix` | raccourci faux à corriger | `fix(macos): corrige la combinaison pour \` |
| `docs` | README, CONTRIBUTING, présentation | `docs: précise les conventions de touches` |
| `chore` | configuration, `.gitignore`, licence | `chore: ignore les fichiers .DS_Store` |

- Le **scope** est le dossier concerné : `macos`, `windows`, `linux`, `terminal`, `firefox`, `reseau`… Omettez-le si la modification touche tout le dépôt.
- La description commence par un verbe au présent, sans majuscule ni point final.

## Nommer les branches

Préfixez la branche avec le même type, puis un nom court en minuscules avec des tirets :

```
feat/vscode
fix/macos-backslash
docs/conventions
```
