# Tableau de bord FinCredit — utilisation et maintenance

## Ouvrir le rapport final
Ouvrir **FinCredit_GRC.pbix** avec une version récente de Power BI Desktop. Le fichier contient le modèle importé et les quatre pages du rapport. Les captures fournies par Maha confirment que les quatre pages affichent les données et les indicateurs attendus. Vérifier les filtres et enregistrer les changements sur une copie de travail.

Le dossier source_pbip/ contient le projet source PBIP/PBIR et le modèle sémantique TMSL. Conserver les deux dossiers voisins du fichier PBIP, puis ouvrir FinCredit_GRC.pbip dans Power BI Desktop et actualiser si nécessaire.

## Pages du rapport
1. **Synthèse GRC** : risques identifiés et hors seuil, conformité des tests ciblés, actions ouvertes, comparaison par criticité.
2. **Cartographie des risques** : matrice gravité-vraisemblance, comparaison actuelle/cible et registre des risques ; segments Nature, Valeur métier et Criticité.
3. **Audit et conformité** : 15 tests, 7 constats, références et résultats de test.
4. **Plan de traitement** : actions ouvertes, échéances, responsables, statuts et tableau de remédiation.

## Modèle sémantique et traçabilité
Le projet source définit 7 tables : Risques, Controles, Constats, Actions, Gravite, Vraisemblance et Niveaux. Les 4 premières correspondent aux CSV fournis ; les 3 autres servent à la matrice et au classement des risques. Les relations sont actives, à sens de filtre simple :
- Risques[ID] (1) → Actions[RisqueID] (*)
- Constats[ID] (1) → Actions[ConstatID] (*)
- Constats[ID] (1) → Controles[Constat] (*)
- Gravite[Gravité] (1) → Risques[G_Actuel] (*)
- Vraisemblance[Vraisemblance] (1) → Risques[V_Actuel] (*)

La table Niveaux reste déconnectée et sert aux mesures de comparaison (TREATAS). Les contrôles conformes ne possèdent pas de constat associé : la clé est vide dans le modèle, ce qui peut faire apparaître la catégorie « (Vide) » ; si nécessaire, masquer celle-ci uniquement dans le visuel des constats par priorité.

Les 17 mesures DAX du projet source figurent dans Mesures_DAX.txt. Les données sont intégrées dans des requêtes Power Query de type #table, sans dépendance à un chemin local.

## Actualiser ou modifier les données
Dans Power BI Desktop, Accueil > Transformer les données > Éditeur avancé permet de consulter la source intégrée. Pour utiliser des données actualisées, remplacer les requêtes de source par des imports CSV/Excel cohérents, maintenir les noms/types de colonnes, appliquer et actualiser. Les CSV fournis ne sont pas liés automatiquement au fichier PBIX ou au classeur Excel.

Si l'on reconstruit le modèle depuis les CSV, importer en UTF-8 avec séparateur point-virgule, convertir les scores/cotations en nombres entiers et Echeance en Date. Transformer le caractère « — » de Controles[Constat] en valeur nulle avant de créer la relation correspondante. Recréer les dimensions et les mesures en suivant le projet source.

## Contrôles de cohérence (sans filtre)
- 10 risques, 9 avec score actuel > 6 ; 3 critiques, 6 élevés et 1 modéré.
- 2 risques cibles faibles, 8 modérés ; ce sont des estimations à valider.
- 15 contrôles testés, 6 conformes, 7 partiels, 2 non démontrés ; 40 % de conformité ciblée, et non la conformité globale ISO 27001.
- 7 constats : 1 critique, 5 élevés, 1 modéré.
- 10 actions ouvertes, 0 clôturée et 0 en retard à la date d'arrêté du 18/12/2026.

Tester le filtre Criticité actuelle = Critique : le registre doit contenir R01, R02 et R05. Réinitialiser ensuite les filtres. Le test interactif final doit être effectué par l'utilisatrice dans Power BI Desktop.

Le cas, les preuves et observations d'audit sont fictifs. Une action ne peut être déclarée clôturée qu'après validation de sa preuve et re-test approprié. Toute nouvelle cotation résiduelle nécessite une validation.

## Contrôle de livraison
Le PBIX final fourni par Maha a été conservé à l'identique, sans modification. Vérification hors ligne : archive interne sans erreur CRC, quatre définitions de pages, 44 visuels et présence d'un modèle DataModel. Les captures d'écran confirment le rendu des quatre pages. Le moteur Power BI n'est pas disponible dans l'environnement de vérification, donc le modèle binaire et le comportement de tous les filtres n'ont pas été réexécutés indépendamment.
