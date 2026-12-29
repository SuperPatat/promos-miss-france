# promos-miss-france

App pour les pronos de la soirée Miss France, en famille.

Une seule page HTML (`index.html`), sans serveur ni compte : tout est enregistré dans le navigateur de l'appareil.

## Comment ça marche

1. **Les 12** : chaque joueur choisit ses 12 demi-finalistes.
2. L'admin saisit les 12 officielles (onglet Admin) : 1 point par bon choix.
3. **Les 5** : chaque joueur choisit 5 parmi les 12 officielles, plus sa Miss France.
4. L'admin saisit les 5 finalistes et la Miss France : 1 point par bonne finaliste, bonus (3 points par défaut) si la Miss France est trouvée.
5. Le classement familial s'affiche dans l'onglet Classement.

## Pour l'édition suivante

- Dans Admin, mettre à jour le nom de l'édition et la liste des candidates, puis ajouter les joueurs.
- « Nouvelle édition » remet les pronos à zéro en gardant les joueurs.
- Penser à mettre aussi à jour la liste par défaut (`DEFAULT_CANDS` dans `index.html`).
- Les données restent sur chaque appareil : exporter la sauvegarde (Admin) avant de changer d'adresse.
