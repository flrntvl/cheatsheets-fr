# Terminal (bash / zsh)

[← Retour au sommaire](../README.md)

Raccourcis d'édition de ligne en mode emacs, le mode par défaut de bash et de zsh. Tous les raccourcis sont donnés pour la configuration par défaut : des outils comme Oh My Zsh peuvent en changer.

**Quelle colonne lire ?** Chaque tableau a une colonne bash et une colonne zsh. Lisez celle du shell de votre système :

| Système | Shell par défaut |
| --- | --- |
| 🍎 macOS (depuis Catalina, 2019) | zsh |
| 🐧 Linux (Ubuntu, Debian, Fedora…) | bash |
| 🪟 Windows | PowerShell, qui a ses propres raccourcis : cette fiche ne s'applique pas. Pour avoir bash, installez Git Bash ou WSL. |

En cas de doute, tapez `echo $0` : la réponse est `bash` ou `zsh` (parfois `-zsh`). Les lignes marquées ⚠️ ne se comportent pas pareil dans les deux shells.

> **Sur macOS :** `Ctrl` est la touche `⌃`, pas `⌘`.

## Déplacement

| Action | bash | zsh |
| --- | --- | --- |
| Début de ligne | `Ctrl A` | `Ctrl A` |
| Fin de ligne | `Ctrl E` | `Ctrl E` |
| ⚠️ Mot précédent | `⌥ ←` (macOS)<br>`Ctrl ←` (Linux, Windows) | `⌥ ←` (macOS) |
| ⚠️ Mot suivant | `⌥ →` (macOS)<br>`Ctrl →` (Linux, Windows) | `⌥ →` (macOS) |

⚠️ Les deux shells ne découpent pas les mots de la même façon. Pour bash, `mon-dossier/fichier` fait trois mots (`mon`, `dossier`, `fichier`). Pour zsh, c'est un seul mot.

## Édition

| Action | bash | zsh |
| --- | --- | --- |
| ⚠️ Effacer ce qui est avant le curseur (garder la suite) | `Ctrl U` | — |
| ⚠️ Effacer toute la ligne, où que soit le curseur | `Ctrl E`, puis `Ctrl U` | `Ctrl U` |
| Effacer ce qui est après le curseur | `Ctrl K` | `Ctrl K` |
| Effacer le mot précédent | `Ctrl W` | `Ctrl W` |
| Coller le texte effacé | `Ctrl Y` | `Ctrl Y` |
| Annuler la dernière modification | `Ctrl X Ctrl U` | `Ctrl X Ctrl U` |
| ⚠️ Mettre la commande de côté pour en taper une autre (elle revient ensuite) | — | `Échap`, puis `Q` |
| ⚠️ Ouvrir la commande dans un éditeur (`$EDITOR`) | `Ctrl X Ctrl E` | — (à activer : voir plus bas) |

## Complétion et historique

| Action | bash | zsh |
| --- | --- | --- |
| Compléter un nom de commande ou de fichier | `⇥` | `⇥` |
| ⚠️ Voir toutes les complétions possibles | `⇥ ⇥` | `⇥` |
| Rechercher dans l'historique | `Ctrl R` | `Ctrl R` |
| Réutiliser le dernier argument de la commande précédente | `Échap`, puis `.` | `Échap`, puis `.` |

## Contrôle

| Action | bash | zsh |
| --- | --- | --- |
| Effacer l'écran | `Ctrl L` | `Ctrl L` |
| Interrompre la commande | `Ctrl C` | `Ctrl C` |
| Fermer le shell (sur une ligne vide) | `Ctrl D` | `Ctrl D` |

## Ajouter à zsh les raccourcis de bash

Certains raccourcis de bash n'existent pas dans zsh par défaut : `Ctrl X Ctrl E` sur tous les systèmes, et `Ctrl ←` / `Ctrl →` si vous utilisez zsh sur Linux ou dans WSL. Pour les avoir, ajoutez ces lignes à votre `~/.zshrc`, puis ouvrez un nouveau terminal. Oh My Zsh active déjà `Ctrl ←` et `Ctrl →`.

```zsh
# Ctrl ← / Ctrl → : mot précédent / mot suivant
bindkey '^[[1;5D' backward-word
bindkey '^[[1;5C' forward-word

# Ctrl X Ctrl E : ouvrir la commande dans l'éditeur
autoload -Uz edit-command-line
zle -N edit-command-line
bindkey '^X^E' edit-command-line
```
