# Advisory Book · Conseiller / Advise

> Proposition OPEBF · v0.1 · non adoptée. Aucun mandat ni engagement. / OPEBF proposal · v0.1 · not adopted. No mandate or commitment.

[Guide commun / Common guide](README.md) · Plateforme / Platform [ ] · version [ ] · périmètre / scope [ ] · pilote / owner [ ] · revue indépendante / independent review [ ] · date UTC [ ] · issue/PR [ ]

**Mandat / Mandate.** Décision attendue [ ], sponsor [ ], exclusions [ ], preuves autorisées [ ], conservation et suppression [ ], intérêt d’OSEF comme intégrateur [ ], relecteur indépendant [ ]. La restitution reste utilisable si le client conserve l’existant. / Decision [ ], sponsor [ ], exclusions [ ], permitted evidence [ ], retention and disposal [ ], OSEF integration interest [ ], independent reviewer [ ]. Deliver usable findings even if the current solution stays.

## 1. Diagnostic adaptable / Adaptable assessment

Pondérations indicatives à convenir avant notation. Aucune certification ni équivalence avec G0–G5. / Agree indicative weights before scoring. This is neither certification nor a G0–G5 rating.

| Axe / Dimension | Poids / Weight | Preuve attendue / Evidence | Note, écart, action / Score, gap, action |
|---|---:|---|---|
| Stratégie / Strategy | 10 | Décision datée / Dated decision | [ ] |
| Architecture | 10 | Inventaire vérifié / Verified inventory | [ ] |
| Usages / Workflows | 10 | Mesure métier / Business measure | [ ] |
| Sécurité / Security | 15 | Test de retrait d’accès / Access removal test | [ ] |
| Données / Data | 10 | Rétention appliquée / Enforced retention | [ ] |
| Résilience / Resilience | 15 | Exercice de reprise / Recovery drill | [ ] |
| Interopérabilité / Interoperability | 10 | Export réimporté / Reimported export | [ ] |
| Coûts / Costs | 10 | Factures rapprochées / Reconciled invoices | [ ] |
| Adoption | 5 | Tâche sans assistance / Unassisted task | [ ] |
| Exploitation / Operations | 5 | Incident chronométré / Timed incident | [ ] |

0 = absence vérifiée / confirmed absence. 1 = ponctuel / ad hoc. 2 = écrit / documented. 3 = appliqué et testé / applied and tested. 4 = mesuré et amélioré / measured and improved. NE = inconnu / unknown.

Score = Σ(poids × note / 4). Exemple, 15 × 3 / 4 = 11,25 points. Si NE, publier la couverture en poids évalués sur 100 et différer la note globale. Un risque critique reste bloquant. / Score = Σ(weight × rating / 4). Example, 15 × 3 / 4 = 11.25 points. For unknowns, report assessed weight out of 100 and defer the overall score. Critical risk remains blocking.

## 2. Comparaison / Options appraisal

Fixer d’abord les critères éliminatoires [ ], volumes [ ], période [ ], devise [ ] et conditions de sortie [ ]. / First agree mandatory criteria [ ], volumes [ ], horizon [ ], currency [ ] and exit terms [ ].

| Option | Bénéfice et preuve / Benefit and evidence | Coût complet / Total cost | Risques et repli / Risk and fallback | Avis motivé / Rationale |
|---|---|---|---|---|
| Maintien optimisé / Optimise current setup | [ ] | [ ] | [ ] | [ ] |
| Coexistence / Coexist | [ ] | [ ] | [ ] | [ ] |
| Migration progressive / Phase in | [ ] | [ ] | [ ] | [ ] |
| Remplacement / Replace | [ ] | [ ] | [ ] | [ ] |

Comparer transition, double exploitation, formation, frais récurrents et sortie à périmètre constant. Tester les hypothèses de volume et de charge qui changent la décision. / Compare transition, parallel operation, training, recurring and exit costs on equal scope. Stress-test volume and effort assumptions that change the decision.

## 3. Mission indicative / Illustrative engagement

J1–2 cadrage et inventaire, J3–5 parcours, sécurité et données, J6–7 coûts et options, J8–9 risques et trajectoire, J10 restitution. / Days 1–2 scope and inventory, 3–5 workflows, security and data, 6–7 costs and options, 8–9 risks and roadmap, 10 executive review.

**Restitution / Readout** — Synthèse, cartographie, preuves et inconnues, options rejetées, cible, coût, risque résiduel, responsable, échéance, avis client et date de réexamen [ ]. Transmettre les questions non résolues au [Lab](engineering.md). Toute prestation ultérieure fait l’objet d’une décision séparée. / Executive summary, map, evidence and unknowns, rejected options, target, cost, residual risk, owner, deadline, client view and review date [ ]. Send unresolved questions to the Lab. Any subsequent engagement requires a separate decision.
