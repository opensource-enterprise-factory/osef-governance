# OSEF · Tableau de bord 2027 / Portfolio dashboard

**Situation au 30 décembre 2026 · Proposition pour revue / Baseline for review.** [Quatre Books](../09-templates/opebf/README.md) · [G0–G5](../governance/ENGINEERING-BUSINESS.md) · [Registre CSV](portefeuille-2027.csv)

Sur 18 dépôts accessibles, 13 unités regroupent les plateformes et programmes techniques. Hors décompte, cinq fonctions transverses couvrent le profil, la veille historique, le portail, la formation et la gouvernance. Un dépôt compte une fois, sans recompter ses Labs. Les sept codes P renvoient à des sources privées, à contrôler en séance restreinte.

13 delivery portfolios from 18 repositories. Profile, intelligence, website, training and governance excluded. Private evidence stays restricted. This is a document sample, not a live system audit.

## Décision proposée / Decision

Priorité à P01 pour une contre-exécution indépendante. Aucun dossier examiné ne permet de confirmer une décision complète G3, G4 ou G5. Ne pas engager de données sensibles ni promettre de SLA sur cette base. / Independently repeat P01 first. No verified production, commercial or managed-service clearance.

| Book | Pièce structurée / Structured | Complément demandé / Missing evidence |
|---|---:|---|
| E · Engineering | 9/13 | Procédure rejouée par un tiers / Independent replay |
| P · Presentation | 2/13 | Démonstration chronométrée et limites / Timed demo and limits |
| S · Sales | 4/13 | Prix, coût, exclusions et capacité / Pricing and capacity |
| A · Advisory | 1/13 | Diagnostic, options et décision client simulée / Sample advisory decision |

D = support dédié ou équivalent structuré, P = élément partiel ou prévu, R = essai rapporté sans contre-exécution, – = non établi dans l’échantillon. D ne mesure ni la complétude ni la conformité. / D structured material, P partial or planned, R reported test, – unknown. Gates are independent evidence signals. No grade is awarded.

| Unité / Source | E | P | S | A | G0 | G1 | G2 | G3 | G4 | G5 |
|---|---|---|---|---|---|---|---|---|---|---|
| [Payment & Banking](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs#readme) | D | P | P | P | P | - | - | - | - | - |
| [AI Engineering](https://github.com/opensource-enterprise-factory/osef-ai-engineering#readme) | P | P | P | P | P | - | - | - | - | - |
| [Compliance](https://github.com/opensource-enterprise-factory/osef-compliance-engineering#readme) | P | P | D | P | P | - | - | - | - | - |
| [Digital Investigation](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering#readme) | D | P | P | P | P | - | - | - | - | - |
| [Circular Electronics](https://github.com/opensource-enterprise-factory/osef-circular-electronics-engineering#readme) | P | - | - | - | P | - | - | - | - | - |
| [Digital Twin](https://github.com/opensource-enterprise-factory/osef-digital-twin-simulation-engineering#readme) | D | P | P | P | P | - | P | - | - | - |
| P01 | D | D | D | D | P | R | P | P | P | P |
| P02 | D | P | - | P | P | - | P | - | - | - |
| P03 | D | P | P | - | P | - | P | - | - | - |
| P04 | D | P | P | P | P | - | P | - | - | - |
| P05 | P | P | - | - | P | - | P | - | - | - |
| P06 | D | P | D | P | P | - | P | - | P | - |
| P07 | D | D | D | P | P | - | P | - | P | - |

## Preuves à produire / Evidence backlog

- **Payment & Banking** — Catalogue de Labs et offre #126. Isoler un paiement synthétique, rejouer un doublon et rapprocher les écritures. / Replay a duplicate and reconcile entries.
- **AI Engineering** — Programme en construction. Comparer deux modèles sur un corpus fixe, mesurer erreurs, coût et latence. / Compare two models on a fixed dataset.
- **Compliance** — Labs proposés, supports #89 et extensions #90. Exporter la preuve d’un contrôle conforme puis défaillant. / Export passing and failing control evidence.
- **Digital Investigation** — Index Labs, meetups et business. Rejouer une investigation fictive et tracer la chaîne de conservation. / Replay a synthetic case with custody records.
- **Circular Electronics** — Migration progressive. Rattacher les sources historiques à un scénario unique de traçabilité sans doublon. / Link legacy evidence to one traceability case.
- **Digital Twin** — Architecture conceptuelle et offres non tarifées. Comparer une simulation au résultat de référence, tolérance fixée avant essai. / Compare simulation to a pre-set tolerance.
- **P01** — Quatre guides et recette partielle. Refaire la restauration isolée, mesurer durée et perte puis contrôler les droits. / Repeat isolated recovery and verify permissions.
- **P02** — Plan de laboratoire. Démontrer la prise en charge, l’escalade et la clôture d’un ticket fictif. / Show a complete ticket lifecycle.
- **P03** — Exécution non attestée. Vérifier les accès puis démontrer le rejet contrôlé d’un changement non conforme. / Check access and show controlled rejection.
- **P04** — Backlog fédéré. Tracer une anomalie de qualité depuis la source synthétique jusqu’au rapport. / Trace a quality defect to its source.
- **P05** — Pilote décrit. Vérifier la synchronisation après coupure et l’absence de données personnelles dans la restitution. / Test offline sync and anonymised output.
- **P06** — Catalogue et procédure. Exécuter deux fois le même changement et tester le retour arrière. / Demonstrate idempotence and rollback.
- **P07** — Supports de démonstration et de vente. Remplacer une maquette par un parcours reproductible avec résultat attendu. / Replace a mock-up with a repeatable test.

## Critères de revue / Review criteria

| Niveau | Preuve et rôle proposé / Evidence and proposed lead |
|---|---|
| G0 Exploration | Produit / Product — besoin, sources, alternative, licences / need, sources, alternative and licences |
| G1 Sandbox | Engineering — versions, données fictives, procédure et résultat reproductible / repeatable synthetic test |
| G2 Incubation | Delivery — architecture, équipe disponible, sprints et démonstrateur / staffed demo plan and working demo |
| G3 Production Ready | Sécurité et exploitation / Security and operations — tests critiques, sécurité qualifiée, procédures validées, restauration mesurée et résilience / tested recovery and operations |
| G4 Commercial Ready | Sales — coûts, prix, contrat, licences, SLA et capacité / reviewed terms, SLA and capacity |
| G5 Enterprise Managed | SRE — support réel, indicateurs sur une période, incidents et améliorations / service records and corrective actions |

## Calendrier proposé / Proposed checkpoints

- **31/03/2027** · Produit et ingénierie — établir 13 fiches G0 et rejouer P01 / document 13 G0 cases and repeat P01.
- **30/06** · Delivery — présenter les G1 reproductibles, chiffrer la capacité avant G2 / review repeatability and staffing.
- **30/09** · Exploitation — instruire G3 pour les seuls candidats éligibles / review eligible recovery and security evidence.
- **31/12** · Direction — examiner G4 puis G5 sur preuves réelles uniquement / assess commercial and service records where eligible.

À chaque revue, conserver la photographie précédente. Ajouter par PR la date, la version, le périmètre, le lien de preuve expurgé, le résultat attendu et obtenu, l’auteur, le relecteur indépendant, la décision et la prochaine échéance. Recalculer chaque ratio D sur le périmètre indiqué. Un passage exige les prérequis et une décision tracée. / Preserve snapshots. Record version, scope, evidence, expected and actual results, author, independent reviewer, decision and next date by PR. Recalculate D coverage after scope changes.

Sources publiques complémentaires / Further evidence · [Payment #126](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/126) · [Compliance #89](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/89) · [Compliance #90](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/90). Les empreintes CSV identifient les README publics lus, les liens de navigation peuvent évoluer. / CSV records public README blob IDs. Navigation links may change.
