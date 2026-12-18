# Changelog

Toutes les évolutions notables d'inventaire-legacy sont notées ici.

## [1.0.0] - 2026-12-18

### Ajouté
- README, CONTRIBUTING, LICENSE, .gitignore et .env.example.
- AUDIT.md (liste des défauts du dépôt) et journal.md.

### Modifié
- Le total TTC est arrondi au centime, avec une TVA à 20 % (#2, PR #9).

### Supprimé
- Les fichiers en trop : target/Panier.class, src/Panier.java.bak et notes.txt (#1, PR #8).
- Les branches mortes test-marc (#3, PR #10), arrondi et nouvelle-tva (#2, PR #9).

### Sécurité
- Le fichier .env, qui contenait une clé d'API, a été retiré de tout l'historique. Il est maintenant ignoré par Git.
