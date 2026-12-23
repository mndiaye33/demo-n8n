# Démo n8n : demandes de contact traitées automatiquement

Exemple d'automatisation construit dans n8n pour une petite entreprise fictive (cabinet comptable) :
formulaire, tri par catégorie et priorité, tableau de suivi, e-mail au cabinet, accusé de réception au prospect,
relance automatique (une seule fois, jamais si la demande est traitée) et alerte e-mail si un scénario échoue.

**Voir la démo :** https://mndiaye33.github.io/demo-n8n/

## Scénarios
Dans `scenarios/`, à importer dans n8n (Workflows, Import from file) :
1. `1-demandes-entrantes.json` : formulaire, tri, tableau, blocage des doublons, e-mails
2. `2-relances-automatiques.json` : relance après un délai (2 min en démo, 3 jours en réel), avec signalement si un envoi échoue
3. `3-alerte-si-un-sc-nario-plante.json` : alerte en cas d'erreur
4. `4-marquer-une-demande-comme-trait-e.json` : lien « marquer comme traitée »

À adapter après import : l'accès e-mail (SMTP ou Gmail), la table « Demandes » (data table n8n avec les colonnes
recue_le, nom, email, entreprise, message, categorie, priorite, statut, relances) et les adresses.
Les contacts et l'entreprise de la démo sont fictifs.

## Contact
Mouhamad Ndiaye · mouhamadoultaha@gmail.com
