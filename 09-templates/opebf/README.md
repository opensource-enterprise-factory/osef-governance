# OSEF Platform Engineering & Business Framework · OPEBF

> Proposition OPEBF · v0.1 · non adoptée. Aucun mandat ni engagement. / OPEBF proposal · v0.1 · not adopted. No mandate or commitment.

[Modèles / Templates](../README.md) · [Cadrage OGEF / OGEF baseline](../../governance/ENGINEERING-BUSINESS.md) · [Technique / Engineering](../../03-engineering-governance/README.md) · [Commerce / Commercial](../../04-commercial-governance/README.md)

**Objet / Purpose.** Relier chaque décision à une preuve, du premier essai à la revue d’exploitation. Cette proposition décline les quatre dimensions OGEF sans remplacer les politiques ni attribuer de niveau à une plateforme. / Connect each decision to evidence from first trial to operational review. This proposal applies the four OGEF dimensions without superseding policy or rating any platform.

## Choisir un modèle / Select a template

| Question / Question | Modèle / Template | Sortie et revue proposée / Output and proposed review |
|---|---|---|
| Que sait-on reproduire ? / What can we reproduce? | [Engineering Book](engineering.md) · BUILD / OPERATE | Tests et reprise vérifiés par un autre opérateur / Tests and recovery verified by a second operator |
| Que peut-on montrer ? / What can we show? | [Presentation Book](presentation.md) · Avant-vente / Presales | Démonstration reliée aux tests, revue métier / Test-backed demo, business review |
| Que peut-on livrer ? / What can we deliver? | [Sales Book](sales.md) · ADVISE / BUILD / OPERATE | Périmètre chiffré, revue capacité et droits / Costed scope, capacity and rights review |
| Quelle décision éclairer ? / What decision needs evidence? | [Advisory Book](advisory.md) · ADVISE | Choix argumenté, contradiction indépendante / Options appraisal with independent challenge |

## Mode d’emploi / How to apply

1. Rechercher les documents et issues existants. Renseigner les champs manquants dans le dépôt de la plateforme par PR. Lier les preuves d’origine et consigner la version du modèle. / Find existing files and issues. Fill gaps in the platform repository by PR. Link original evidence and record the template version.
2. Définir un périmètre précis par version et environnement. Utiliser les modèles RFC, ADR et RACI déjà disponibles. Justifier toute rubrique sans objet. / Scope each release and environment. Use existing RFC, ADR and RACI templates. Explain any inapplicable section.
3. Ne déposer ici ni contrat, donnée client, rémunération, secret ou preuve brute sensible. Lier uniquement des éléments communicables. / Keep contracts, client data, individual compensation, secrets and sensitive raw evidence out of this repository. Link only shareable material.
4. Faire relire par une personne distincte. Enregistrer avis, conflits, réserves, dates et conditions de réexamen dans le [registre prévu](../../10-decision-register/README.md). Une fusion documentaire ne déclenche ni adoption, ni vente, ni mise en production. / Obtain independent review. Record opinions, conflicts, reservations, dates and reassessment triggers in the decision register. A documentation merge does not trigger adoption, sale or production.

## Lecture des niveaux existants / Applying existing maturity levels

| Niveau / Stage | Preuve minimale proposée / Suggested evidence | Motif de report / Reason to defer |
|---|---|---|
| G0 Exploration | Besoin, alternative, licence et source / Need, alternative, licence and source | Origine inconnue / Unknown provenance |
| G1 Sandbox | Essai isolé reproductible / Repeatable isolated trial | Données ou accès non maîtrisés / Uncontrolled data or access |
| G2 Incubation | Architecture, capacité, backlog et démo bornée / Architecture, capacity, backlog and scoped demo | Périmètre invérifiable / Unverifiable scope |
| G3 Production Ready | Tests critiques, sécurité, restauration, exploitation et documentation / Critical tests, security, restore, operations and documentation | Une preuve critique manque / Missing critical evidence |
| G4 Commercial Ready | Prix revu, contrat, licences, SLA justifiés et capacité / Reviewed price, contract, licensing, supported SLA and capacity | Promesse sans moyens / Unfunded commitments |
| G5 Enterprise Managed | Support effectif, incidents mesurés et amélioration / Operational support, measured incidents and improvement | Service non suivi / Unmonitored service |

Une étude indépendante peut évaluer une technologie expérimentale. Elle ne qualifie pas le produit étudié pour la production. Une régression déclenche une nouvelle revue des promesses concernées. / Independent advice may assess experimental technology. It does not qualify that product for production. Reassess affected claims after a regression.

## Cycle indicatif sur 90 jours / Illustrative 90-day cycle

| Revue / Review | Livrable et décision / Output and decision |
|---|---|
| J1–15 | Inventaire, risques, capacité NAWA et mesures initiales. Choisir un usage / Inventory, risks, NAWA capacity and baseline. Select one use case |
| J16–30 | Essai et répétition, déterminer les limites de présentation / Trial and rehearsal, define presentation limits |
| J31–45 | Reproduction indépendante et premier diagnostic interne / Independent replay and initial internal assessment |
| J46–60 | Confronter scénarios et coûts, décider du périmètre pilote / Compare options and costs, decide pilot scope |
| J61–75 | Pilote autorisé ou simulation, vérifier reprise et sortie / Authorised pilot or simulation, check recovery and exit |
| J76–90 | Revue des preuves, réserves et suites par pilier / Review evidence, gaps and next steps by pillar |

**Suivi hebdomadaire / Weekly tracking** — Couverture des tests, étapes démontrées, propositions acceptées, décisions restituées et charge sur heures confirmées. Pour chaque mesure indiquer période, source, numérateur, dénominateur, pilote et action. Si la base manque, noter NE. / Track test coverage, demonstrated steps, accepted proposals, decisions presented and workload against confirmed hours. Record period, source, numerator, denominator, owner and action. Mark unknowns as unassessed.

## Exemple pilote / Pilot example

[Digital Workplace · PR #150](https://github.com/opensource-enterprise-factory/osef-essentiel-digital-workplace/pull/150) · [Plan et quatre Books à la fusion / Plan and four Books at merge](https://github.com/opensource-enterprise-factory/osef-essentiel-digital-workplace/blob/db2a2fa8ce89e4da3613c171e6dd62ef89ce8f26/docs/piliers-90-jours/README.md)

Exemple de traçabilité — une réserve mobile entraîne un nouvel essai technique, une limite explicite en démonstration, une exclusion de devis et une option de coexistence à évaluer. Ne pas transposer les tarifs, affectations ni résultats du pilote. / Traceability example — a mobile caveat triggers a technical retest, a demo limitation, a quotation exclusion and a coexistence option to assess. Do not carry over pilot prices, assignments or outcomes.
