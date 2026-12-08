# skills-compta-fr

> Skills d'assistant IA pour les cabinets d'expertise comptable français.
> Méthodes de contrôle réutilisables et jeux de test **entièrement fictifs**.

⚠️ **Projet en phase initiale.** Ce dépôt vient d'être créé. Il n'a pas encore d'utilisateurs ni de contributeurs externes connus. Il contient un seul skill de démonstration. Rien ici n'a été validé par un organisme professionnel.

## À quoi ça sert

Proposer des **skills** (des fiches d'instructions qu'un assistant IA peut suivre) pour préparer des tâches courantes en cabinet comptable. Le premier exemple est une pré-revue de balance avant la révision du bilan.

Les skills suivent le format ouvert [Agent Skills](https://agentskills.io) : un dossier contenant un fichier `SKILL.md`. Selon la documentation de l'outil utilisé, ils peuvent servir avec différents agents.

## Pour qui

- Les collaborateurs et chefs de mission en cabinet d'expertise comptable.
- Les personnes qui construisent des assistants IA pour la comptabilité française.

## Ce qu'on y trouve aujourd'hui

| Élément | État |
|---|---|
| `skills/pre-revision-bilan/` | Brouillon v0.1, expérimental |
| `exemples/balance-fictive-01/` | Balance inventée avec 5 anomalies volontaires et résultat attendu |
| Code, connecteurs, intégrations | Aucun |

## Principes

1. **L'assistant prépare, l'humain valide.** Un skill ne passe aucune écriture, n'envoie aucun mail et ne modifie aucune donnée comptable. Il produit des constats et des propositions. Le professionnel décide et agit.
2. **Confidentialité.** Aucune donnée réelle dans ce dépôt : ni client, ni montant, ni document, ni secret. Voir [SECURITY.md](SECURITY.md).
3. **Cas fictifs.** Les sociétés et les montants des exemples sont inventés et signalés comme tels.
4. **Sources.** Une règle comptable ou fiscale citée renvoie à une source officielle, ou porte la mention « à vérifier ». Les seuils de contrôle (par exemple une variation de 50 %) sont des **paramètres d'exemple** : ce ne sont pas des normes.

## Structure

```
.
├── README.md
├── LICENSE
├── SECURITY.md
├── CONTRIBUTING.md
├── .gitignore
├── skills/
│   └── pre-revision-bilan/
│       └── SKILL.md
└── exemples/
    └── balance-fictive-01/
        ├── balance.csv
        └── resultat-attendu.md
```

## Utilisation

1. Copiez le dossier `skills/pre-revision-bilan/` dans le répertoire de skills de votre agent. L'emplacement dépend de l'outil : consultez sa documentation.
2. Testez d'abord sur `exemples/balance-fictive-01/balance.csv`, puis comparez avec `resultat-attendu.md`.
3. Avant d'utiliser un dossier réel, vérifiez où le modèle traite les données (local ou cloud). Vérifiez aussi que cet usage respecte vos obligations de secret professionnel, le RGPD et les règles de votre cabinet.

## Contribuer

Voir [CONTRIBUTING.md](CONTRIBUTING.md). Toute contribution doit utiliser uniquement des données fictives.

## Limites connues

- Un seul skill, pas encore éprouvé sur un nombre significatif de dossiers.
- Les contrôles visent le PCG français (règlement ANC n° 2014-03, à vérifier sur [anc.gouv.fr](https://www.anc.gouv.fr)). Ils ne couvrent pas les plans comptables sectoriels (associations, assurances, etc.).
- Un modèle de langage peut se tromper, notamment sur les calculs : les montants doivent être recontrôlés par un humain.
- Ce dépôt ne remplace ni les normes professionnelles, ni le jugement de l'expert-comptable.

## Licence

MIT : voir [LICENSE](LICENSE).
