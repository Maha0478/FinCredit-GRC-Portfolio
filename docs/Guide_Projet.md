# FinCredit Maroc — Portfolio GRC cybersécurité

**Maha Ghassat | Étudiante ingénieure en cybersécurité (ESI) | Cas pratique fictif | Situation au 18 décembre 2026**

## Mission
Concevoir un dispositif de gouvernance, de gestion des risques et de conformité (GRC) pour le processus de crédit numérique d’un établissement de financement fictif : cadrer le SMSI, cartographier les actifs et les risques, définir les traitements, évaluer des contrôles et suivre les écarts.

La société, les preuves, les observations, les propriétaires et les résultats d’audit sont simulés. Ce dossier n'est ni un audit réel ni une certification ISO 27001.

## Parcours et livrables

| Étape | Dossier | Livrable |
|---|---|---|
| 1. Gouvernance | 01_Cadrage | Cadrage du SMSI et modèle de PSSI |
| 2. Inventaire | 02_Inventaire | Les cinq CSV originaux de Maha, conservés sans modification : 4 valeurs métier, 10 biens supports, 26 dépendances et deux échelles DIC |
| 3. Risques | 03_EBIOS | Étude EBIOS RM : cinq ateliers et traitement |
| 4. Pilotage | 04_Pilotage | Classeur Excel intégré (11 onglets) |
| 5. Audit | 05_Audit | Rapport d'audit ciblé et CSV de 75 observations synthétiques |
| 6. Reporting | 06_PowerBI | Rapport Power BI natif PBIX, projet source PBIP sous source_pbip/, quatre tables CSV, 17 mesures DAX et guide |

## Commencer

1. Lire les PDF de cadrage et de PSSI, puis consulter les CSV de l'inventaire. Pour les ouvrir dans Excel, importer en UTF-8, en choisissant le séparateur indiqué par l'aperçu.
2. Lire l'étude EBIOS RM. Distinguer valeurs métier, biens supports, événements redoutés, sources de risque, scénarios et contrôles. Six risques font l'objet d'une analyse ciblée EBIOS ; quatre complètent l'analyse via le socle.
3. Ouvrir le classeur `04_Pilotage/04_Registre_GRC_FinCredit_Maroc.xlsx`. Le Dashboard est la synthèse. Suivre le fil **Risques → Cotations → PTR → Actions → Tests / Constats / Preuves**.
4. Les cellules destinées à être saisies ou modifiées sont signalées par un fond jaune clair. Éviter d'écraser les formules. Le paramètre de date d'arrêté et le seuil de traitement sont dans Paramètres. Le score est G × V, avec des échelles de 1 à 4. Les seuils sont des conventions de ce cas et non des seuils imposés par ISO.
5. Pour clore une action, renseigner la preuve de réalisation, confirmer sa validation et effectuer le re-test adapté. Comparer ensuite la cotation actuelle et la cotation résiduelle effectivement validée. Ne pas confondre cible estimée et résultat obtenu.
6. Consulter l'audit : chaque constat renvoie aux tests, preuves et actions. Les observations sont synthétiques et ne proviennent d'aucun système réel.
7. Ouvrir le rapport natif FinCredit_GRC.pbix dans Power BI Desktop. Il comporte quatre pages, dont le rendu et les indicateurs ont été observés sur les captures fournies. Le projet source PBIP est inclus pour la reproductibilité. Les CSV et la source du modèle sont des instantanés, non une connexion dynamique au classeur.

## Résultats initiaux du cas

- 10 risques identifiés ; 9 dépassent le seuil choisi (> 6).
- 3 risques critiques, 6 élevés, 1 modéré.
- 0 risque cible au-dessus du seuil si l'efficacité des mesures proposées est démontrée ; ce n'est pas un résultat réalisé.
- 15 contrôles ciblés : 6 conformes à leurs critères de test, 7 partiels, 2 non démontrés (40 % de conformité sur cet échantillon uniquement).
- 7 constats ; 10 actions proposées, aucune clôturée au départ.
- Déclaration d'applicabilité de travail : 93 identifiants de mesures de l'annexe A, 15 examinés, 78 à examiner. La sélection et les exclusions doivent être justifiées avant validation ; ce n'est pas une SoA finalisée.

## Références méthodologiques

- ISO/IEC 27001:2022 : exigences du SMSI ; ISO/IEC 27002:2022 : mesures de sécurité.
- ISO/IEC 27005:2022 : gestion des risques de sécurité de l'information ; ISO 31000:2018 : principes et cadre de management des risques.
- ANSSI : méthode EBIOS Risk Manager — https://cyber.gouv.fr/la-methode-ebios-risk-manager
- ISO 19011 : lignes directrices pour l'audit des systèmes de management.
- CNDP : https://www.cndp.ma/ ; DGSSI : https://www.dgssi.gov.ma/ — vérifier l'applicabilité précise des obligations légales (lois marocaines 09-08, 05-20, textes d'application et exigences sectorielles). Le RGPD peut également s'appliquer selon son champ territorial et matériel ; ce n'est pas automatique.
- Microsoft Learn : https://learn.microsoft.com/fr-fr/power-bi/

Les documents sont rédigés comme un exercice pédagogique. La réalisation complète d'un SMSI exigerait des entretiens, des preuves réelles, des décisions approuvées, une évaluation des exigences juridiques applicables et un suivi dans le temps.
