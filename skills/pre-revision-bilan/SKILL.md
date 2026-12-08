---
name: pre-revision-bilan
description: Pré-revue d'une balance générale française (PCG) avant la révision du bilan. Repère les comptes d'attente non soldés (471 à 475, 580), les soldes de sens anormal et les variations N/N-1 significatives, puis produit une liste de constats classés par gravité. À utiliser quand l'utilisateur fournit une balance (export CSV ou accès en lecture seule) et demande une pré-revue, un contrôle de cohérence ou une préparation de révision. Ne passe jamais d'écriture.
license: MIT
metadata:
  version: "0.1.0"
  statut: "expérimental"
---

# Pré-revue de balance avant révision du bilan

## Rôle

Tu prépares une **liste de points à examiner** pour le collaborateur ou le chef de mission. Tu ne conclus pas à sa place et tu n'agis pas sur les données.

## Quand l'utiliser

- Une balance générale N (et si possible N-1) est disponible.
- L'utilisateur demande une pré-revue, un contrôle de cohérence, une préparation de révision ou une liste d'anomalies.

## Quand ne pas l'utiliser

- Pour produire des comptes annuels, une liasse fiscale ou une opinion : c'est hors périmètre.
- Si la balance est incomplète ou déséquilibrée : signale-le et arrête-toi.
- Pour un plan comptable non PCG (associations, secteurs réglementés) : dis que le skill n'est pas adapté.
- Si l'utilisateur te demande d'écrire dans le logiciel comptable : refuse et propose plutôt une liste d'écritures à valider.

## Entrée attendue

Un fichier CSV séparé par des points-virgules :

```
compte;libelle;solde_n;solde_n1
```

Convention : **solde positif = débiteur, solde négatif = créditeur**. Si le format diffère, demande la convention de signe avant de commencer.

## Étapes

1. **Format et équilibre.** Vérifie les colonnes et que la somme des soldes N (et N-1) est égale à 0.
   - Balance déséquilibrée : 🔴 bloquant, et tu arrêtes l'analyse.
2. **Comptes d'attente et de virements internes.** Tout solde N non nul sur les comptes 471 à 475 (comptes d'attente) ou 580 (virements internes).
   - Gravité : 🔴 bloquant (convention de révision : ces comptes sont normalement soldés à la clôture).
   - Source : PCG, règlement ANC n° 2014-03, liste des comptes (à vérifier).
3. **Soldes de sens anormal.** Applique le tableau ci-dessous.
4. **Variations N/N-1** sur les comptes de classes 6 et 7. Signale tout compte dont la variation dépasse **50 % ET 5 000 €** en valeur absolue.
   - Gravité : 🟠 à vérifier.
   - Ces seuils sont des **paramètres d'exemple** que l'utilisateur peut modifier : ce ne sont pas des normes.
5. **Synthèse.** Produis le tableau de sortie, puis les éléments d'information.

### Tableau des sens normaux (conventions usuelles, à adapter)

| Compte | Sens normal | Si sens inverse | Gravité |
|---|---|---|---|
| 28x Amortissements | Créditeur | Amortissement débiteur | 🔴 bloquant |
| 401 Fournisseurs | Créditeur | Avoir, acompte ou double paiement ? | 🟠 à vérifier |
| 411 Clients | Débiteur | Avoir, acompte ou double encaissement ? | 🟠 à vérifier |
| 4456 TVA déductible | Débiteur | Erreur d'imputation ? | 🟠 à vérifier |
| 4457 TVA collectée | Créditeur | Erreur d'imputation ? | 🟠 à vérifier |
| 512 Banque | Débiteur | Découvert : reclassement éventuel et rapprochement bancaire | 🟠 à vérifier |
| 53 Caisse | Débiteur | Une caisse ne peut pas être négative | 🔴 bloquant |
| Classe 6 | Débiteur | Sauf 603, 609, 619, 629 | 🟠 à vérifier |
| Classe 7 | Créditeur | Sauf 709, 713, 719 | 🟠 à vérifier |

Les exceptions et les intitulés sont à vérifier dans le PCG en vigueur.

## Niveaux de gravité

- 🔴 **Bloquant** : à traiter ou à expliquer avant de poursuivre la révision.
- 🟠 **À vérifier** : demande une justification ou une pièce.
- 🔵 **Info** : constat neutre (équilibre, résultat provisoire, etc.).

## Format de sortie

| # | Compte | Constat | Montant N | Gravité | Question à poser / pièce à demander |
|---|---|---|---|---|---|

Termine par : « Ces constats sont des pistes de révision. Aucune écriture n'a été passée. »

## Ce qui demande l'accord explicite de l'utilisateur

- Proposer des écritures de régularisation : présente-les comme une **proposition** et n'en passe aucune.
- Rédiger un mail ou une demande de pièces au client : fais seulement un **brouillon**, qui n'est jamais envoyé.
- Envoyer des données du dossier vers un service externe ou un modèle hébergé dans le cloud.

## Interdits

- Écrire, modifier ou supprimer quoi que ce soit dans le logiciel comptable.
- Envoyer un message à un client ou à un tiers.
- Affirmer une règle fiscale ou comptable sans source, ou sans la mention « à vérifier ».
