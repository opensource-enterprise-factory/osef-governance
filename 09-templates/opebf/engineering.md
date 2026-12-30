# Engineering Book · Construire / Build

> Proposition OPEBF · v0.1 · non adoptée. Aucun mandat ni engagement. / OPEBF proposal · v0.1 · not adopted. No mandate or commitment.

[Guide commun / Common guide](README.md) · Plateforme / Platform [ ] · version [ ] · périmètre / scope [ ] · pilote / owner [ ] · revue indépendante / independent review [ ] · date UTC [ ] · issue/PR [ ]

**Décision / Decision** — Peut-on reconstruire, sécuriser, exploiter et reprendre cette version sur la cible indiquée ? / Can this release be rebuilt, secured, operated and recovered on the stated target?

## 1. Cadrage et architecture / Scope and design

- Problème, utilisateurs, parcours critiques, exclusions, volumes et contraintes réseau [ ]. / Problem, users, critical journeys, exclusions, volumes and network constraints [ ].
- Relier veille, alternatives dont statu quo, licences, arbitrage et condition de réexamen à un ADR existant [ ]. / Link research, alternatives including no change, licences, choice and reconsideration trigger to an existing ADR [ ].
- Joindre schéma logique et détail de déploiement [ ]. Distinguer Lab, pilote et production, frontières de confiance, flux, identités, état persistant et points uniques de panne. / Link logical and deployment views [ ]. Separate Lab, pilot and production, trust boundaries, flows, identities, persistent state and single points of failure.

| Composant / Component | Version et empreinte / Version and digest | Source, licence, SBOM | Données et accès / Data and access | Responsable et fin de support / Owner and end of support |
|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [ ] |

## 2. Exécution reproductible / Repeatable delivery

1. Issue [ ] → PR [ ] → avis indépendant [ ] → contrôles CI sur SHA [ ] → autorisation [ ] → exécution IaC [ ]. Rejouer sur cible vide et comparer la seconde exécution. / Record issue, PR, independent review, CI on exact SHA, authorisation and IaC run. Replay on a clean target and compare the second run.
2. Vérifier droits minimaux, MFA, stockage et rotation des secrets, scans et exceptions datées [ ]. Suspendre si un prérequis critique échoue. / Check least privilege, MFA, secret storage and rotation, scans and dated exceptions [ ]. Stop on a failed critical prerequisite.
3. Décrire seuil d’arrêt, retour à la version précédente, compatibilité des données et vérification par un tiers [ ]. / Describe stop threshold, rollback, data compatibility and independent verification [ ].

| ID du test / Test ID | Préconditions et données fictives / Setup and synthetic data | Étapes et attendu / Steps and expected result | Observé et preuve / Actual and evidence | Écart, correction et nouvel essai / Gap, fix and retest |
|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [ ] |

## 3. Exploitation et reprise / Operations and recovery

- Indicateur, fenêtre, objectif interne, seuil, alerte reçue, personne de relais, procédure et exercice de panne [ ]. / Indicator, window, internal objective, threshold, delivered alert, backup operator, runbook and failure drill [ ].
- Sauvegarde cohérente, rétention, accès séparé et test isolé sans écriture vers la source [ ]. Mesurer incident → acceptation (RTO observé) et écart incident → dernière donnée retrouvée (perte temporelle). Comparer aux objectifs RTO/RPO [ ]. / Record consistent backup, retention, separate access and isolated restore without source writes [ ]. Compare incident-to-acceptance time and age of last recovered record at incident time against RTO/RPO targets [ ].
- Vérifier contenu, droits et transaction métier. Attester le nettoyage de la cible [ ]. / Check content, permissions and a business transaction. Record target cleanup [ ].

**Sortie / Output** — Périmètre démontrable [ ], blocages [ ], avis et date de réexamen [ ]. Relier au [Presentation Book](presentation.md). Documenter une contribution amont reproductible après anonymisation et revue, sans envoi implicite. / Demonstrable scope [ ], blockers [ ], opinion and review date [ ]. Link to presentation. Prepare a reproducible upstream candidate after redaction and review, with no automatic submission.
