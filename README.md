# Démo n8n : demandes traitées automatiquement

Deux exemples construits dans n8n pour des entreprises fictives : un plombier (demandes de devis) et un cabinet comptable.
Même principe : formulaire, tri par catégorie et priorité, tableau de suivi, e-mail à l'entreprise, confirmation au client,
relance automatique (une seule fois, jamais si la demande est traitée) et alerte e-mail si un scénario échoue.

**Voir la démo :** [plombier](https://mndiaye33.github.io/demo-n8n/) · [cabinet comptable](https://mndiaye33.github.io/demo-n8n/cabinet.html)

## Scénarios
Plombier dans `scenarios-artisan/`, cabinet dans `scenarios/`. Les quatre fichiers ont le même rôle dans les deux dossiers, à importer dans n8n (Workflows, Import from file) :
1. `1-demandes-entrantes.json` : formulaire, tri, tableau, blocage des doublons, e-mails
2. `2-relances-automatiques.json` : relance après un délai (2 min en démo, 3 jours en réel), avec signalement si un envoi échoue
3. `3-alerte-si-un-sc-nario-plante.json` : alerte en cas d'erreur
4. `4-marquer-une-demande-comme-trait-e.json` : lien « marquer comme traitée »

À adapter après import : l'accès e-mail (SMTP ou Gmail), la table « Demandes » (data table n8n avec les colonnes
recue_le, nom, email, entreprise, message, categorie, priorite, statut, relances) et les adresses.
Pour le plombier, la table s'appelle « Devis » et « entreprise » est remplacée par telephone et commune.
Les contacts et l'entreprise de la démo sont fictifs.

**Relier l'alerte de panne :** n8n perd ce lien à l'import. Dans les réglages (Settings) des scénarios 1, 2 et 4,
choisir le scénario 3 comme « Error workflow », enregistrer, puis publier. Sans cela, une panne n'envoie pas l'alerte générale.

## À prévoir avant un vrai client
- Remettre le délai de relance à 3 jours, et vérifier une fois par heure au lieu de chaque minute.
- Remplacer l'adresse `localhost` du lien « Marquer comme traitée », et protéger ce lien.
- Ajouter une protection contre les robots et une mention sur les données personnelles au formulaire.
- La relance dépend du clic sur « Marquer comme traitée », pas d'une réponse envoyée par e-mail.

## Contact
Mouhamad Ndiaye · mouhamadoultaha@gmail.com
