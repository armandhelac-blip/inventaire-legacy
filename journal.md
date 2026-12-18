# Journal du TP 06

## J1 - 16/12/2026

J'ai lancé creer-depot.sh, le dépôt inventaire-legacy est créé.
Hash du premier commit (git rev-list --max-parents=0 HEAD) : 35d6e84b496321ddad524eb60daa529a0f1347b4





test-marc : j'ai fait git log main..origin/test-marc. Elle a un commit "wip"

qui ajoute "// essai". Rien d'utile, on la supprime.
J3 - 18/12 09h15 : avant de fusionner arrondi et nouvelle-tva.

Les 2 branches changent la même ligne de Panier.java (return de totalTtc).

nouvelle-tva met la TVA à 5,5 %, arrondi au centime.

Je pense que git va mettre un conflit. Il faut garder les deux :

le bon taux (que je confirme avec le prof) + l'arrondi.


