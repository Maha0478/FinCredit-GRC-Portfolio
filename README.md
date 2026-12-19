# FinCredit Maroc — Portfolio GRC cybersécurité

**Maha Ghassat** · Étudiante ingénieure en sécurité des systèmes d’information et cyberdéfense (ESI, Rabat)  
**Projet personnel | Étude de cas fictive | Situation au 18 décembre 2026**

> Démarche de gouvernance, gestion des risques et conformité pour le processus de crédit numérique d’une entreprise financière fictive. Le projet relie l’inventaire des actifs, les risques cyber, les contrôles de sécurité, les constats d’audit et les actions de remédiation.

## Aperçu du tableau de bord

![Synthèse du tableau de bord FinCredit Maroc dans Power BI Desktop](docs/images/synthese.webp)

## 1. Problématique et objectifs

Comment structurer un SMSI et donner à la direction une vision exploitable de ses risques cyber et de ses écarts de sécurité dans un contexte de crédit numérique ?

- Définir le périmètre du SMSI et une politique de sécurité de l’information.
- Inventorier les valeurs métier, les biens supports, leurs dépendances et leurs besoins DIC.
- Analyser et cartographier les risques à l’aide d’EBIOS Risk Manager et d’une cotation gravité × vraisemblance.
- Identifier les contrôles nécessaires, simuler un audit ciblé et documenter les écarts.
- Piloter les traitements et les remédiations dans Excel et Power BI.

## 2. Résultats de l’étude de cas

| Indicateur | Situation initiale |
|---|---:|
| Valeurs métier | 4 |
| Biens supports | 10 |
| Dépendances cartographiées | 26 |
| Risques identifiés | 10 |
| Risques au-dessus du seuil de traitement (> 6) | 9 |
| Risques critiques / élevés / modérés | 3 / 6 / 1 |
| Contrôles ciblés évalués | 15 |
| Tests conformes / partiels / non démontrés | 6 / 7 / 2 |
| Conformité sur les contrôles ciblés | 40 % (6/15) |
| Constats d’audit | 7 |
| Actions de remédiation ouvertes | 10 |

Les scores cibles sont des estimations après traitement. Ils ne constituent pas des risques résiduels déjà validés. Les 40 % représentent uniquement les contrôles examinés, pas un taux global de conformité ISO 27001.

## 3. Démarche GRC

~~~mermaid
flowchart LR
    A["Cadrage du SMSI et PSSI"] --> B["Inventaire et dépendances"]
    B --> C["Analyse des risques EBIOS RM"]
    C --> D["Cartographie et traitement"]
    D --> E["Contrôles, tests et SoA de travail"]
    E --> F["Audit simulé et constats"]
    F --> G["Actions correctives"]
    G --> H["Pilotage Excel / Power BI"]
    H -. "Revue et réévaluation" .-> C
~~~

### Référentiels et connaissances mobilisés

| Domaine | Référence et application |
|---|---|
| SMSI | ISO/IEC 27001:2022 — cadrage, politique, objectifs et approche par les risques |
| Mesures de sécurité | ISO/IEC 27002:2022 — analyse de contrôles et grille de tests |
| Management des risques | ISO/IEC 27005:2022, principes ISO 31000 et méthode EBIOS RM |
| Audit | Démarche inspirée d’ISO 19011 : périmètre, critères, preuves, constats et suivi |
| Contexte marocain | Prise en compte des enjeux de protection des données personnelles et de cybersécurité ; vérification du champ d’application des lois 09-08 et 05-20 requise en situation réelle |

## 4. Livrables et organisation du dépôt

| Dossier | Contenu principal |
|---|---|
| [01_Cadrage](01_Cadrage/) | [Cadrage du SMSI](01_Cadrage/01_Cadrage_SMSI_FinCredit_Maroc.pdf), [PSSI](01_Cadrage/01bis_PSSI_FinCredit_Maroc.pdf) |
| [02_Inventaire](02_Inventaire/) | Valeurs métier, biens supports, dépendances et échelles DIC (CSV) |
| [03_EBIOS](03_EBIOS/) | [Étude EBIOS RM structurée en cinq ateliers](03_EBIOS/03_Analyse_EBIOS_RM_FinCredit_Maroc.pdf) |
| [04_Pilotage](04_Pilotage/) | [Registre GRC Excel](04_Pilotage/04_Registre_GRC_FinCredit_Maroc.xlsx) : 11 onglets, cotations, PTR, Gap Analysis, SoA de travail, tests et preuves |
| [05_Audit](05_Audit/) | [Rapport d’audit simulé](05_Audit/08_Rapport_Audit_FinCredit_Maroc.pdf), observations synthétiques |
| [06_PowerBI](06_PowerBI/) | Rapport natif PBIX, [projet source PBIP/PBIR](06_PowerBI/source_pbip/), données CSV, mesures DAX et guide |
| [docs](docs/) | [Guide détaillé du projet](docs/Guide_Projet.md) et captures du rapport |

## 5. Restitution Power BI

Le rapport comporte quatre pages, 44 visuels dont des segments interactifs, 17 mesures DAX et un modèle sémantique avec cinq relations définies dans le projet source.

### Cartographie des risques

![Matrice de criticité et registre des risques](docs/images/cartographie.webp)

### Audit et conformité

![Résultats des tests, constats et références contrôlées](docs/images/audit-conformite.webp)

### Plan de traitement et remédiation

![Actions, responsables, statuts et échéances](docs/images/plan-traitement.webp)

### Ouvrir les fichiers

1. Télécharger le dépôt (**Code > Download ZIP**) ou le cloner.
2. Ouvrir le [registre GRC Excel](04_Pilotage/04_Registre_GRC_FinCredit_Maroc.xlsx).
3. Ouvrir le [rapport Power BI Desktop](06_PowerBI/FinCredit_GRC.pbix). Pour consulter la définition éditable, ouvrir [FinCredit_GRC.pbip](06_PowerBI/source_pbip/FinCredit_GRC.pbip) en conservant les deux dossiers .Report et .SemanticModel adjacents.
4. Le [guide Power BI](06_PowerBI/Guide_PowerBI.md) décrit le modèle, l’actualisation des données et les contrôles de cohérence. Les [mesures DAX](06_PowerBI/Mesures_DAX.txt) sont aussi disponibles séparément.

Les données du rapport sont un instantané intégré au modèle ; les CSV fournis ne sont pas reliés automatiquement au registre Excel.

## 6. Limites et perspectives

- **Étude de cas fictive.** Aucun système, client, journal ou document confidentiel d’un établissement réel n’est utilisé.
- **Audit simulé.** 75 observations synthétiques documentent les tests ciblés ; aucune certification ou conclusion globale n’est revendiquée.
- **SoA de travail.** 15 mesures examinées sur 93 références ; 78 restent à étudier et les justifications doivent être validées.
- **Traitement des risques.** Les actions sont proposées et restent ouvertes à la date d’arrêté. Leur efficacité et les risques résiduels doivent être vérifiés.
- **Vérification du rapport.** Les quatre pages ont été ouvertes dans Power BI Desktop et les indicateurs affichés concordent avec les résultats de l’étude. La vérification de tous les filtres et le re-test des contrôles restent à effectuer.

Ce projet constitue une mise en pratique de la GRC appliquée à un contexte financier simulé, et non une prestation de conseil, d’audit ou de certification réalisée pour une entreprise réelle.

## Ressources méthodologiques

- [ISO/IEC 27001 — sécurité de l’information](https://www.iso.org/standard/27001)
- [ANSSI — EBIOS Risk Manager](https://cyber.gouv.fr/la-methode-ebios-risk-manager)
- [CNDP Maroc](https://www.cndp.ma/)
- [DGSSI Maroc](https://www.dgssi.gov.ma/)
- [Microsoft Learn — Power BI](https://learn.microsoft.com/fr-fr/power-bi/)
