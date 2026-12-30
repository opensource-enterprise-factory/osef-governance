# OGEF-001 — International Commercial Open Source Governance Benchmark

> Projet de travail / Working draft — non adopté / not adopted. Analyse documentaire, pas un audit de conformité ni un avis juridique. Aucune nomination, décision commerciale ou adoption autorisée.

Issue [OGEF-001 #1](https://github.com/opensource-enterprise-factory/osef-governance/issues/1); consultation 2026-12-30. **Analyse documentaire exécutée sur les 20 cas / Documentary review completed on 20 cases**, soumise à relecture indépendante. Ne constitue pas un audit exhaustif des entreprises ni une preuve d'application effective. Les sources et limites sont documentées.

## Synthèse / Executive summary
- Modèle institutionnel : les fondations montrent l'intérêt de déléguer la technique sans déléguer automatiquement l'autorité juridique/financière. CNCF et OpenInfra appartiennent à LF; MariaDB distingue fondation et société. OSEF doit concevoir des fonctions claires avant des entités.
- Modèle économique : la valeur commerciale peut porter sur expertise, maintenance, qualification, sécurité, support et services managés. Les modèles d'édition payante existent mais ne sont pas automatiquement préférables; aucune conclusion de rentabilité ou tarification sur les seules sources.
- Open Source : vérifier la licence par version/édition, et distinguer OSI, source-available, propriétaire; les cas Elastic, HashiCorp, MongoDB, Odoo illustrent pourquoi ce contrôle est indispensable.
- NAWA : séparer volontariat et mission rémunérée; engagement libre et preuves, rôles non-code, retrait et transfert, pas de promesse de SLA non contractualisée. Code FR/EN, canal confidentiel et recours indépendant avant adoption.
- OSEF : prioriser chartes et sécurité de la communauté, gate IP, puis maturité, upstream, offres et audit; ni nomination ni adoption.

English: Separate legal/financial authority from technical stewardship; foundation, company and project structures cannot be conflated. Revenue may derive from support, managed services, integration and assurance, not merely code access. Verify licensing per version/edition; protect volunteer time and distinguish paid missions. Prioritize charter, conduct and independent appeal; license gate, evidence-based maturity, upstream, service governance and audit. No appointments or adoption.

## Livrables / Deliverables
- [Matrice comparative / Comparative matrix](MATRIX.md)
- [Recommandations OSEF et NAWA / Recommendations and 90-day roadmap](RECOMMENDATIONS.md)
- [Registre des sources / Source register](SOURCES.md)
- 20 fiches individuelles FR/EN / 20 bilingual cases:
  - [01 — Linux Foundation](cases/01-linux-foundation.md) — Fondation / foundation
  - [02 — Apache Software Foundation](cases/02-apache.md) — Fondation / foundation
  - [03 — Cloud Native Computing Foundation (CNCF)](cases/03-cncf.md) — Programme/fondation au sein de LF / LF-hosted foundation
  - [04 — Eclipse Foundation](cases/04-eclipse.md) — Fondation / foundation
  - [05 — OpenInfra Foundation](cases/05-openinfra.md) — Programme/fondation au sein de LF / LF-hosted foundation
  - [06 — Open Source Initiative (OSI)](cases/06-osi.md) — Organisation de normalisation/association non lucrative / nonprofit standards advocate
  - [07 — Red Hat](cases/07-red-hat.md) — Entreprise / company
  - [08 — Canonical / Ubuntu](cases/08-canonical.md) — Entreprise et projet communautaire / company and community project
  - [09 — SUSE / openSUSE](cases/09-suse.md) — Entreprise et projet communautaire / company and community project
  - [10 — GitLab](cases/10-gitlab.md) — Entreprise / company
  - [11 — Elastic](cases/11-elastic.md) — Entreprise / company
  - [12 — Grafana Labs](cases/12-grafana.md) — Entreprise / company
  - [13 — HashiCorp](cases/13-hashicorp.md) — Entreprise / company
  - [14 — MongoDB](cases/14-mongodb.md) — Entreprise / company
  - [15 — Nextcloud](cases/15-nextcloud.md) — Entreprise / company
  - [16 — Percona](cases/16-percona.md) — Entreprise / company
  - [17 — MariaDB Corporation / MariaDB Foundation](cases/17-mariadb.md) — Entreprise + fondation distincte / distinct company and foundation
  - [18 — Odoo](cases/18-odoo.md) — Entreprise / company
  - [19 — WSO2](cases/19-wso2.md) — Entreprise / company
  - [20 — Aiven](cases/20-aiven.md) — Entreprise / company

## Méthode et limites / Method and limitations
Grille initiale : statut, mandat et vote, contribution, conduite/recours, IP/licences, économie, transparence et risques; vérifier sources institutionnelles, docs, textes de licence, dépôts et date/version. 87 entrées de sources primaires (certaines URL réutilisées); ouverture directe ou extrait indexé signalé dans le registre. Les sources non datées et non figées ne sont pas traitées comme contractuelles actuelles. Ne pas confondre documentation et exécution; ND indique absence de preuve dans le corpus. Aucun classement global ni score arbitraire. Voir limites Odoo et WSO2 dans [registre](SOURCES.md).

Method: review institutional and technical documents, conduct, licenses and product/offer information; record version/date and scope, distinguish corporate/foundation/project; mark unknowns and direct access limitations, do not infer actual performance. Independent review pending.

## Recette / Acceptance
- [x] 20 cas distincts, 20 fiches bilingues.
- [x] Matrice qualitative et recommandations reliées aux chantiers.
- [x] Sources primaires, date de consultation et limites documentées.
- [ ] Relecture indépendante, vérifications directes restantes et validation de PR.
- [ ] Adoption institutionnelle distincte (hors OGEF-001).

## Cadrage initial préservé / Original scope
Le cadrage du corpus et la grille sont conservés dans l'historique de la PR #13 et du commit de fusion 8bf6e339aa121307c4dff2fff1d80e3b0f35b68b. Charges initiales 16 h indicatives, non pointage réalisé.