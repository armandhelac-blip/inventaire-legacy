# REX - Galaan

## Ce que j'ai fait
- Issue #4 : CHANGELOG.md de la version 1.0.0 (commit bc888d7, PR #11). Chaque ligne renvoie à son issue et à sa PR.
- Issue #4 : tag annoté v1.0.0 sur le commit 0c39d2a (git cat-file -t v1.0.0 affiche « tag ») et release v1.0.0, avec des notes de version écrites pour le client.
- Issue #12 : deux défauts ajoutés dans AUDIT.md, l'absence de tests et les prix en double (commit 9d7b1d2, PR #14).

## Mes reviews
- PR #8 : vérifié en local que la branche compile et que le .gitignore couvre target/, *.class et *.bak. Commentaire sur notes.txt, ligne 1 : les tests notés dans ce fichier n'étaient dans aucune issue. Ça a donné l'issue #12.
- PR #9 : commentaire sur src/Panier.java, ligne 9 : le return est indenté avec une tabulation, pas avec des espaces.
- PR #13 : commentaire sur AUDIT.md, ligne 19 : le paragraphe « Si le dépôt avait déjà été public » avait été supprimé, et les points faisaient doublon avec ma PR #14. J'ai demandé des changements.

## Ce qui a coincé
- gh et javac n'étaient pas installés sur mon PC : je les ai installés avec winget.
- OneDrive bloquait la suppression du dossier target/ à chaque changement de branche. Il fallait répondre n.
- Les PR #9 et #10 ont été mergées avant ma review.
- Le Bloc-notes a enregistré AUDIT.md avec des fins de ligne Windows. Je les ai corrigées avec sed avant le commit.

## Ce que je referais autrement
- Fixer avec l'équipe, dès le début, qui relit quoi et attendre les deux reviews avant de merger.
- Installer et tester les outils (gh, javac) avant la séance.
