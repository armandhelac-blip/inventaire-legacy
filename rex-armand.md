# REX - Armand

## Ce que j'ai fait
- J1 : audit du dépôt dans AUDIT.md et journal.md (commit dbf7c4a).
- J1 : retrait du .env de tout l'historique avec git filter-repo, puis .gitignore et .env.example (commit 72a3f88).
- J1 : README, CONTRIBUTING et LICENSE (commit 0d0c390).
- J2 : publication sur GitHub, ajout de Marin et Galaan, protection de main, milestone v1.0.0, issues #1 à #7 et board.
- Issue #1 : suppression de target, Panier.java.bak et notes.txt (commit 83e5f90, PR #8).

## Mes reviews
- PR #9 : src/Panier.java ligne 9, ok pour garder 20 % avec l'arrondi.
- PR #10 : journal.md ligne 12, ok pour supprimer test-marc.
- PR #11 : CHANGELOG.md ligne 12, cohérent avec la PR #9.
- PR #14 : AUDIT.md ligne 14, bien vu pour le double.
- PR #16 : AUDIT.md ligne 15, ok pour la constante de TVA.
- PR #18 : .mailmap ligne 1, ok pour regrouper m.durand avec Marc Durand.
- PR #15 : REX de Galaan validé.

## Ce qui a coincé
- Au début on trouvait pas comment valider une PR, au final on l'a fait avec gh pr review.
- Mes premiers commentaires de review étaient pas accrochés à une ligne, je les ai rajoutés après.
- Pour la TVA, on savait pas quel taux garder. On a gardé 20 % car rien ne justifiait 5,5 %.
- La PR #10 avait un conflit dans journal.md avec la #9, il a fallu garder les deux textes.

## Ce que je referais autrement
- Mettre un .gitignore dès le début pour que le .env et target rentrent jamais.
- Mieux se répartir les tâches au début, pour pas faire deux fois le même point (PR #13 et #14).
