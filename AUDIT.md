# Audit

1. .env (commit "fix") : il y a une clé d'API dedans. Tout le monde peut la voir. On l'enlève de tout l'historique et on le met dans le .gitignore.
2. target/Panier.class : c'est un fichier compilé, ça a rien à faire sur git. On le supprime et on l'ignore.
3. src/Panier.java.bak : vieille copie inutile, git garde déjà les versions. On le supprime.
4. notes.txt : une todo list dans un txt. On la remplace par le README et des issues.
5. Messages de commit nuls ("fix", "final VRAI", "wip"...) : on comprend rien. On met des règles dans CONTRIBUTING.md.
6. Marc a deux identités (Marc Durand et m.durand) : ça compte deux personnes. On fait un .mailmap.
7. Branche test-marc : branche morte avec juste "// essai". On vérifie et on la supprime.
8. Branches arrondi et nouvelle-tva : elles modifient la même ligne. On demande au prof laquelle garder et on fusionne par PR.
9. Pas de README, CONTRIBUTING, LICENSE ni .gitignore : on les ajoute.
10. Aucune version : on fait un CHANGELOG et un tag v1.0.0.
11. Aucun test (src/) : rien ne vérifie le calcul du panier ou du stock. Si on change le taux de TVA ou l'arrondi, on ne voit pas si on a cassé quelque chose. C'était déjà noté dans notes.txt. On le prévoit après la 1.0.0.
12. Prix en double (src/Panier.java, totalTtc) : un double ne garde pas les centimes exacts. Avant l'arrondi, le programme affichait 18.599999999999998 au lieu de 18.6. L'arrondi (#2) corrige l'affichage, mais plus tard il faudra passer à BigDecimal.
13. Taux de TVA écrit en dur (src/Panier.java, totalTtc) : le 1.20 est directement dans le calcul. Si le taux change, il faut modifier le code à la main. On le mettrait dans une constante nommée.


## Si le dépôt avait déjà été public

Il aurait fallu en plus changer la clé direct chez le fournisseur, parce qu'elle a pu être copiée. Puis réécrire l'historique, faire un push --force et dire à tout le monde de re-cloner.

