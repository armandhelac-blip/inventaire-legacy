# REX - Marin

## Ce que j'ai fait
- Issue #2 (J3) : conflit entre arrondi et nouvelle-tva (PR #9). J'ai écrit ma prédiction dans journal.md avant de fusionner (commit f108143), puis j'ai fusionné les deux branches et résolu le conflit (commit ca275ec). On garde 20 % + l'arrondi au centime.
- Issue #3 : vérification et suppression de la branche morte test-marc (commit 86a06f2, PR #10).
- Audit : ajout du point 13, taux de TVA écrit en dur dans Panier.java (commit 2ba7221, PR #16).

## Mes reviews
- PR #8 : commentaire sur target/Panier.class, ce fichier n'a rien à faire dans le dépôt.
- PR #11 : CHANGELOG.md ligne 19, bien d'avoir mis le retrait du .env dans Sécurité.
- PR #19 : REX d'Armand validé, commentaire ligne 27.

## Ce qui a coincé
- Pour la TVA, on savait pas quel taux garder. J'avais d'abord écrit que le prof l'avait confirmé, je l'ai corrigé : on garde 20 % parce que c'est le taux normal et que rien ne justifiait 5,5 %.
- La PR #10 avait un conflit dans journal.md avec la #9 (les deux ajoutaient du texte au même endroit). J'ai fait git pull origin main et j'ai gardé les deux textes.
- Ma première PR d'audit (#13) faisait doublon avec celle de Galaan et effaçait un paragraphe par erreur. Je l'ai fermée et j'ai refait une PR propre (#16) avec un point nouveau.

## Ce que je referais autrement
- Mieux se répartir les tâches au début, pour pas faire deux fois le même point.
- Demander la réponse du client avant de trancher le conflit.