# Matrice comparative / Comparative matrix

> Projet de travail / Working draft — non adopté / not adopted. Analyse documentaire, pas un audit de conformité ni un avis juridique. Aucune nomination, décision commerciale ou adoption autorisée.
Date 2026-12-30. 20 cas, pas 20 entités juridiquement indépendantes (CNCF et OpenInfra dans LF; MariaDB associe entreprise et fondation distinctes). Comparaison qualitative; aucun classement ni score global, car corpus hétérogène. Les cellules résument les fiches; cliquer sur le nom pour preuves, date/version, limites et traduction. ND = non établi ici, jamais preuve d'absence.

| Cas / Case | Institution / body | Technique / contributor governance | Conduite / ethics | IP / licences | Modèle / business | Transparence / evidence | Transposition |
|---|---|---|---|---|---|---|---|
| [01 Linux Foundation](cases/01-linux-foundation.md) | Statuts; Board | Chartes par projet | Code éthique; conflits | Par projet | Membres / projets | Statuts publics | Mandats par domaine |
| [02 Apache Software Foundation](cases/02-apache.md) | Board / PMC | Votes releases/committers | CoC communautaire | Politique ASF; par artefact | Fondation | Mandats et votes | PMC + séparation merge/release |
| [03 Cloud Native Computing Foundation (CNCF)](cases/03-cncf.md) | LF + Governing Board | TOC et niveaux maturité | Comité / ombudsperson | Charte IP; exceptions | Écosystème et événements | Charte et TOC | Gates + recours |
| [04 Eclipse Foundation](cases/04-eclipse.md) | Board / EMO | Élections, étapes et revues | Conduct Committee | Due diligence; EPL-2.0 handbook | Écosystème | Processus public | Gate IP / graduation |
| [05 OpenInfra Foundation](cases/05-openinfra.md) | LF + Governing Board | OpenStack TC élections | CoC et signalement | Par projet; ND tag | Écosystème | Board, élections | Séparation stratégie/technique |
| [06 Open Source Initiative (OSI)](cases/06-osi.md) | Nonprofit / Board | Revue de licences | Listes + staff procédure | OSD; SSPL non OSI | Mission éducative | Statuts, liste licences | Taxonomie / récusation |
| [07 Red Hat](cases/07-red-hat.md) | Entreprise; Board ND | Upstream first | Guide travail/perso; recours ND | Composants; contrat distinct | Abonnement support | Guidelines / FAQ | Services et upstream |
| [08 Canonical / Ubuntu](cases/08-canonical.md) | Entreprise / Ubuntu Council | Technical Board | Ubuntu CoC v2.0 | Multi-composants | Ubuntu Pro | Mandats et docs | Conseils distincts |
| [09 SUSE / openSUSE](cases/09-suse.md) | Entreprise / openSUSE Board | Upstream first, non-code | openSUSE CoC | Politique OSI; composants | Support entreprise | Politique publique | OSS production/consommation |
| [10 GitLab](cases/10-gitlab.md) | Entreprise / Handbook | Stewardship / contributions | CoC | MIT parts; CLA/DCO | Open core + tiers | Handbook | Règles offre et contribution |
| [11 Elastic](cases/11-elastic.md) | Entreprise; Board ND | CLA; autorité ND | CoC | ELv2/SSPL; AGPL portions | Options commerciales | FAQ/CLA | Veille relicensing |
| [12 Grafana Labs](cases/12-grafana.md) | Entreprise; Board ND | Issues/PR | Forum guidelines | AGPL-3.0-only par défaut; exceptions | Enterprise premium | Docs et licence | Frontière noyau/extensions |
| [13 HashiCorp](cases/13-hashicorp.md) | Entreprise; groupe ND | Communauté; pouvoir ND | Guidelines | Terraform >=1.6 BUSL; autres distincts | CE / éditions payantes | Licence/FAQ | Réversibilité |
| [14 MongoDB](cases/14-mongodb.md) | Entreprise; Board ND | Communauté; droits ND | CoC multi-espaces | SSPL serveur; drivers Apache-2.0 | Atlas / Enterprise | FAQ + OSI | Gate hébergement |
| [15 Nextcloud](cases/15-nextcloud.md) | Entreprise + communauté | Contributions | CoC | AGPLv3 / serveur or later | Abonnement/partenaires | FAQ + licence | Digital Workplace SLA |
| [16 Percona](cases/16-percona.md) | Entreprise; Board ND | Contributions externes | CoC cité | MySQL 8.4 GPLv2; docs CC BY | Support bases | FAQ / copyright | Data OPERATE |
| [17 MariaDB Corporation / MariaDB Foundation](cases/17-mariadb.md) | Fondation + Corporation | Mérite / dépôt gouvernance | CoC fondation | Server GPLv2 | Dons + abonnement Enterprise | Gouvernance publique | Pare-feu intérêts |
| [18 Odoo](cases/18-odoo.md) | Entreprise; Board ND | Listes; merge ND | CoC mailing lists | 19 CE LGPLv3; EE restreint, index | Éditions/partenaires | Docs direct bloqué | Catalogue édition/module |
| [19 WSO2](cases/19-wso2.md) | Entreprise historique; statut ND | Build et fixes upstream | ND ici | IS master Apache-2.0; anciens exemples | Support 5.8 / historique | Redirection à vérifier | Contracter sur preuves |
| [20 Aiven](cases/20-aiven.md) | Entreprise; OSPO 2022 | OSPO / upstream | CoC | Par logiciel/tag, ND | Services data managés | Blog et dépôt | OSPO léger |

## Lecture transversale / Cross-case interpretation
- Institution : distinction entre règles de fondation, entreprise et projet; une instance technique ne signe pas automatiquement un contrat.
- Contribution : distinguer participation, revue, merge et release; preuve du mérite incluant documentation et mentorat.
- Éthique : code publié n'atteste pas efficacité; définir recours, récusation et confidentialité.
- IP : licence par composant/version et mode de distribution, non par marque; ne pas assimiler SSPL ou BUSL à une licence OSI sur la version restreinte.
- Économie : plusieurs modèles peuvent coexister; abonnement support, intégration, hébergement, open core, donations; aucune corrélation causale de performance établie.
- Transparence : règles publiques, données privées; pas de classement.

English: Separate foundation, corporate and project mandates; distinguish participation, review, merge and release; a published CoC is not proof of enforcement; verify license by component/version/distribution, not brand; commercial models coexist and do not establish causal performance; publish rules without publishing sensitive data.