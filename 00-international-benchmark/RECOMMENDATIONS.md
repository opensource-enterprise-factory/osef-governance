# Recommandations OSEF & NAWA / OSEF & NAWA recommendations

> Projet de travail / Working draft — non adopté / not adopted. Analyse documentaire, pas un audit de conformité ni un avis juridique. Aucune nomination, décision commerciale ou adoption autorisée.
Issue [OGEF-001 #1](https://github.com/opensource-enterprise-factory/osef-governance/issues/1). Recommandations propres à OSEF, non conclusions juridiques des organisations. Voir [matrice](MATRIX.md). Les vingt fiches sont des preuves documentaires, non observations d'exécution.

## Orientation cible / Target design
Un référentiel public maître (osef-governance), diffusion contrôlée via .github après adoption, projets opérationnels autonomes dans un mandat. Gouvernance stratégique et financière distincte du conseil technique et des PMC. Pour le collectif NAWA, proposer en phase 1 une équipe légère qui cumule des fonctions compatibles, sans cumuler décision et contrôle dans le même dossier. Les six instances du cadre cible sont des fonctions proposées: Governing Board, Executive Committee, Technical Steering Council, Business & Strategy Council, Community & NAWA Council, Ethics Risk & Compliance Council. Ne pas créer entités juridiques ni nommer de titulaires avant étude et décision.

A canonical public repo; adopted policies distributed through .github only; project autonomy within a charter. Separate strategic/financial accountability, technical oversight and project decisions. Lightweight compatible roles initially, with recusal and independent review. Six proposed functions, no appointments or separate legal entities assumed.

## Décisions prioritaires / Priority decisions

| Priorité | Proposition / Proposal | Preuves d'inspiration / Source cases | Livrable / Owner work item | Critère |
|---|---|---|---|---|
| P0 | Mandats, délégations, mécanisme de vote et récusation / Mandates, voting, recusal | [LF](cases/01-linux-foundation.md), [ASF](cases/02-apache.md), [OSI](cases/06-osi.md), [MariaDB](cases/17-mariadb.md) | #2, #4, #10 | Séparation demandeur/décideur; quorum et appel prévus; aucun engagement par un rôle non habilité |
| P0 | Code FR/EN, signalement sécurisé, non-représailles, procédure contradictoire / Conduct and safe reporting | [CNCF](cases/03-cncf.md), [Eclipse](cases/04-eclipse.md), [OpenInfra](cases/05-openinfra.md), [Ubuntu](cases/08-canonical.md) | #3, #10 | Canal privé opérationnel, accusé et délai indicatifs à valider, récusation et recours indépendant testés sur cas fictif |
| P0 | Classification des licences et droits / License taxonomy and rights | [OSI](cases/06-osi.md), [Elastic](cases/11-elastic.md), [HashiCorp](cases/13-hashicorp.md), [MongoDB](cases/14-mongodb.md), [Odoo](cases/18-odoo.md) | #9 | SBOM, tag/SHA, SPDX/texte, obligations, mode de distribution, revue exceptions avant offre/release |
| P1 | Parcours NAWA volontaire / Voluntary NAWA ladder | [ASF](cases/02-apache.md), [Eclipse](cases/04-eclipse.md), [SUSE](cases/09-suse.md), [GitLab](cases/10-gitlab.md), [HashiCorp](cases/13-hashicorp.md) | #5 | Contribution non-code reconnue, disponibilité choisie, retrait documenté, droits minimaux, aucune affectation sans accord |
| P1 | Gates G0–G5, PMC, PR-only / Evidence gates | [CNCF](cases/03-cncf.md), [Eclipse](cases/04-eclipse.md), [ASF](cases/02-apache.md), [Grafana](cases/12-grafana.md) | #6 | Chaque promotion revue par pair distinct, preuve de tests, sécurité, restauration, licence, dépendances, rollback |
| P1 | Upstream first et OSPO léger / Upstream-first and lightweight OSPO | [Red Hat](cases/07-red-hat.md), [SUSE](cases/09-suse.md), [Aiven](cases/20-aiven.md), [WSO2](cases/19-wso2.md) | #6, #9 | backlog upstream, liens PR, délai, exceptions motivées et révisées; pas de soumission externe automatique |
| P1 | Offres ADVISE/BUILD/OPERATE et assurance / Service value | [Red Hat](cases/07-red-hat.md), [Canonical](cases/08-canonical.md), [Nextcloud](cases/15-nextcloud.md), [Percona](cases/16-percona.md), [Aiven](cases/20-aiven.md) | #7 | SKU existants, preuves lab, capacité, couverture horaire, SLA contractuel, réversibilité; pas de lancement commercial automatique |
| P2 | Modèle financier et IP contractuelle / Financial and contractual controls | [MariaDB](cases/17-mariadb.md), [GitLab](cases/10-gitlab.md), [Odoo](cases/18-odoo.md), [Grafana](cases/12-grafana.md) | #8, #9 | Budget, marge, ségrégation, rémunération préalable à mission; distinguer don, abonnement, rémunération et propriété; aucun taux fixé |
| P2 | Diffusion, mesure et audit / Rollout and audit | [GitLab](cases/10-gitlab.md), [Eclipse](cases/04-eclipse.md), [OpenInfra](cases/05-openinfra.md) | #11, #12 | Source maître, liens versionnés, audit et baseline; adoption par acte séparé |

## Modèle de décision proposé / Proposed decision design
| Sujet | Proposition responsable (rôle, non nommé) | Validation / control |
|---|---|---|
| Mission, budget, partenariat structurant | Board | délibération documentée, conflit déclaré, compétence juridique préalable |
| Roadmap, capacité et coordination | Executive | Board pour engagements hors délégation |
| Architecture, standards et passage G3 | TSC / PMC | revue indépendante, RACI par projet, contrôle IP/sécurité |
| Merge | Maintainer habilité | PR, CI, relecteur indépendant, droits minimaux |
| Release et graduation | PMC / TSC | preuves et décision distinctes du merge |
| Offres et contractualisation | Business / représentant légal habilité | validation coûts, capacité, droits, SLA; séparation signature / vente |
| Participation NAWA | Community | consentement, preuves de contribution, revues d'accès; pas de punition pour indisponibilité seule |
| Signalement | Ethics | instruction confidentielle, pas de dossier public; recours par personne indépendante; si conflit, déport |
| Dépenses et rémunérations | Autorité habilitée | séparation demandeur/approbateur/paye, justificatifs, accord avant mission |

Proposer décision ordinaire au consensus ou majorité simple avec quorum explicite; modification fondamentale à majorité renforcée (2/3 comme hypothèse) après définition mandats, quorum et droit local. Ne pas considérer ces paramètres adoptés; un cas où le quorum est perdu par récusations doit être suspendu plutôt que forcé. Aucun seuil financier ni droit de vote individuel n'est fixé ici.

English: strategic matters require documented authority and conflicts review; maintainers merge only reviewed changes; release acceptance is separate; contracts signed by legal delegate after capacity, license and cost checks; volunteer consent and safe offboarding; ethics decisions confidential and appeal independent. Consensus first; majority/quorum and enhanced majority are draft choices pending review.

## NAWA : opérationnalisation / Implementation
1. Onboarding: candidature, disponibilité choisie, compétences, accord sur la charte après adoption, sécurité et confidentialité; droits limités; dossier personnel hors GitHub public.
2. Contribution: tâches petites et asynchrones, PR only, état et preuves; mentorat, doc et veille comptent. Pas de disponibilité permanente supposée.
3. Progression: candidat → membre → contributeur → maintainer/lead selon compétences et revues, voies non techniques parallèles. Rôles temporaires et revus; pas de promotion automatique.
4. Indisponibilité: signaler dès que possible, réaffecter par issue, handover, rotation des droits si nécessaire; retrait libre, distinguer manquement au code et indisponibilité.
5. Mission client: accord écrit préalable sur périmètre, temps, rémunération, responsabilités, assurance, confidentialité et droits. Ne pas financer un SLA de production par disponibilité NAWA non contractualisée.
6. Conflits: déclarer engagement employeur et intérêts; pas d'utilisation de ressources employeur ni divulgation client sans autorisation.
7. Éthique: signalement confidentiel, personne indépendante, écoute contradictoire proportionnée, non-représailles, recours. La procédure et sa durée doivent être validées avec avis juridique avant effet.

English: consent-based onboarding and time commitment, small asynchronous PR work, non-code recognition, evidence-based technical/nontechnical pathways, safe handover/offboarding, explicit paid-mission scope and compensation, no implicit 24/7 volunteer SLA, conflict declarations and confidential independent conduct handling.

## Modèle d'ingénierie / Product readiness
| Gate | Preuve minimale proposée |
|---|---|
| G0 — WATCH | pertinence, dépendances, source et licence par version, sponsor métier à confirmer |
| G1 — LAB | scénario reproductible, versions figées, données synthétiques, résultats |
| G2 — INCUBATION | architecture/ADR, backlog, équipe consentante, tests et limites démo |
| G3 — PRODUCTION READY | sécurité, supply chain/SBOM, CI, sauvegarde/restauration, SLO et reprise validés, revue indépendante |
| G4 — COMMERCIAL READY | offre existante, TCO, capacité, limites SLA, droits et contrats validés |
| G5 — OPERATE | exploitation autorisée, runbooks, astreinte contractualisée, incidents, réversibilité, mesures client |

Aucune revendication de certification ou conformité externe. Passage en production et contact client restent décisions distinctes. Un gate peut être suspendu/reculé si preuve perdue.

## 90 jours proposés / Indicative 90 days
- J1–30: #2 charte, #3 CoC, #4 gouvernance, #5 NAWA; arbitrer règles et canal sécurisé; préparation #9 licence. Réestimer la charge si avis juridique requis.
- J31–60: #6 gates, #7 offres, #8 finance, #9 IP; simuler Digital Workplace et un Lab Data/Fraud sans déploiement ni client réel; préparer #10 risques et éthique.
- J61–90: #10 procédures, #11 plan diffusion, #12 kit adoption et audit; aucun basculement sans adoption distincte. Séquence réelle selon dépendances des issues.

## KPI proposés (baseline ND) / Metrics (baseline ND)
- Membres ayant accepté version approuvée / membres actifs; 100% cible, pas mesuré.
- Repos couverts / repos dans le périmètre; 100%, inventaire initial nécessaire.
- Décisions structurantes avec trace / décisions recensées; 100%.
- Releases avec preuves sécurité/IP et revue / releases candidates; 100%.
- Missions contractées avant exécution / missions commerciales; 100%.
- Contributions upstream documentées / contributions retenues, sans objectif de quantité arbitraire.
- Dossiers de conduite traités selon procédure / dossiers clos, agrégés sans révéler identité; éviter petites cellules ré-identifiantes. Pas d'objectif zéro signalement.
- Revue trimestrielle, responsables de mesure à désigner, preuves et méthode définies avant reporting.

## Validation distincte / Separate approval
Fusion de cette étude = lecture et conservation, aucune adoption. À soumettre ensuite : choix de structure juridique (juridiction et fiscalité), mandat/quorum, politique de rémunération, canal et responsables indépendants de signalement, politiques IP/licences, sécurité. Pas de nomination, transaction ou contact externe.