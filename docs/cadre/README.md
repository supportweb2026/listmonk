# Cadre d'Echo (copie de listmonk)

Echo est l'outil d'envoi de newsletters et d'e-mails en masse d'IDO : listes d'abonnés, campagnes,
modèles, statistiques, désinscription. C'est une copie de [listmonk](https://github.com/knadh/listmonk)
(logiciel libre, licence AGPL v3), suivie telle quelle.

## Règles propres à ce dépôt
- On suit l'amont : pas de modification du code sans raison écrite dans ce fichier.
- Aucun secret ni fichier de configuration réel dans le dépôt (`config.toml` et `.env` sont exclus).
  Le dépôt est public.
- Licence AGPL : le code modifié d'un service proposé en ligne doit rester disponible (dépôt public).

## Décisions
| Date | Décision | Pourquoi |
| --- | --- | --- |
| 28/12/2026 | Structure figée IDO : GitHub + Cloudflare | Décision de Jimmy |
| 28/12/2026 | Echo reste sur un serveur dédié (Go + PostgreSQL, ne tourne pas sur Workers) : exception à décider | Contrainte technique |

## À confirmer
- Configuration et version exactes du service en ligne (non versionnées aujourd'hui).
- Marque Echo (nom, logo), domaine d'envoi authentifié (SPF, DKIM, DMARC), sauvegarde quotidienne hors serveur.
