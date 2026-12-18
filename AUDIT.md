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

10\. Aucune version : on fait un CHANGELOG et un tag v1.0.0.

11\. Prix stockés dans un double (src/Panier.java) : un double calcule des décimales approximatives (0.1 + 0.2 ne fait pas exactement 0.3), ce qui est dangereux pour de l'argent. On passerait à BigDecimal ou à des centimes entiers, dans une tâche à part.

12\. Aucun test ni vérification automatique : rien ne vérifie que le total TTC est juste, et le projet n'est compilé qu'à la main avec javac. Le comportement a déjà changé avec le conflit de TVA sans qu'aucun contrôle ne le signale. On ajouterait un petit test et une GitHub Action qui compile et lance ce test.

\# Si le dépôt avait déjà été public



