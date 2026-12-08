# Sécurité et confidentialité

Ce dépôt est **public**. Tout ce qui y est publié peut être copié et indexé, et peut rester dans l'historique Git même après suppression.

## Ne jamais publier

- Les données clients : noms, SIREN, adresses, balances, FEC, grands livres, factures, relevés, bulletins de paie, mails, captures d'écran.
- Les données du cabinet : nom des collaborateurs, chemins de dossiers, noms de serveurs, procédures internes non publiques.
- Les secrets : clés API (Anthropic, Pennylane, etc.), jetons, mots de passe, contenu de fichiers `.env`, fichiers de configuration personnels.
- Les journaux (logs) d'agent ou les historiques de conversation, qui peuvent contenir tout ce qui précède.

Rappel : l'expert-comptable est tenu au secret professionnel (ordonnance n° 45-2138 du 19 septembre 1945, art. 21, à vérifier sur Légifrance). Les données personnelles relèvent aussi du RGPD.

## Checklist avant chaque publication

- [ ] Les exemples sont inventés et signalés « fictifs ».
- [ ] Aucun nom réel de client, de cabinet ou de personne.
- [ ] Aucun montant issu d'un dossier réel, même arrondi ou modifié.
- [ ] Aucun chemin de dossier local (`C:\...`, `\\serveur\...`, etc.).
- [ ] Aucune clé, aucun jeton, aucun `.env`. Recherchez `sk-`, `key`, `token`, `password`, `Bearer`.
- [ ] Aucune capture d'écran d'un logiciel contenant des données réelles.
- [ ] Le fichier `.gitignore` est en place.

## En cas de publication accidentelle

1. **Révoquez immédiatement** la clé ou le jeton exposé, auprès du fournisseur concerné. Le supprimer du dépôt ne suffit pas.
2. Supprimez le fichier, puis suivez la documentation GitHub « Removing sensitive data from a repository » pour nettoyer l'historique.
3. S'il s'agit de données clients, prévenez votre responsable : une notification RGPD peut être nécessaire (à vérifier selon le cas, voir cnil.fr).

## Signaler un problème

N'ouvrez **pas** d'issue publique contenant des données. Utilisez le signalement privé de GitHub (« Report a vulnerability »), s'il est activé sur ce dépôt.
