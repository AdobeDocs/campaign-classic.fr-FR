---
product: campaign
title: Créer un rapport
description: Découvrez les étapes principales pour créer un rapport
feature: Reporting, Monitoring
exl-id: 4c2aad47-0e2d-4d0b-8898-b437f4a05e11
TQID: 'https://experienceleague.adobe.com/ikcjJaLsw4qYhd4wCaSTlg4FP-QYL33R--V3lnUAaV0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: cfda811a-e413-43a4-adf0-7370888f5cfc
    internal-label: Customize reports
  - id: afe938ea-bc18-44a4-a3fb-03e1031466cb
    internal-label: Cubes and multidimensional analysis
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 00c9aab788ae3d4fb600d08b9ab9604e3a14d7af
workflow-type: ht
source-wordcount: '1021'
ht-degree: 100%
---
# Création d’un rapport{#creating-a-new-report}



Pour créer un rapport, les étapes sont les suivantes :

1. Ouvrez l&#39;Explorateur Adobe Campaign et, depuis le nœud **[!UICONTROL Administration > Paramétrage]**, sélectionnez le dossier **[!UICONTROL Rapports]**.
1. Cliquez sur le bouton **[!UICONTROL Nouveau]** situé au-dessus de la liste des rapports.
1. Choisissez **[!UICONTROL Créer un nouveau rapport depuis un modèle]** et cliquez sur **[!UICONTROL Suivant]**.

   ![](assets/s_ncs_advuser_report_wizard_new_01.png)

1. Choisissez le modèle de rapport dans la liste déroulante.

   * Le modèle **[!UICONTROL Rapport étendu]** permet de créer un rapport paramétré à l&#39;aide d&#39;un diagramme.
   * Le rapport **[!UICONTROL Distribution qualitative]** permet de faire des statistiques sur tous types de données (ex. nom d&#39;une société, domaine d&#39;email, etc.).
   * Le rapport **[!UICONTROL Distribution quantitative]** permet de faire des statistiques sur des données qui peuvent être mesurées ou comptées (ex. montant d&#39;une facture, âge d&#39;un destinataire).

   Pour plus d&#39;informations sur ces modèles de rapport, consultez [cette section](../../reporting/using/about-descriptive-analysis.md).

1. Saisissez le nom du rapport et sa description dans les champs correspondants. Indiquez le **[!UICONTROL schéma]** sur lequel s&#39;appliquera le rapport.

   ![](assets/s_ncs_advuser_report_wizard_020.png)

1. Enregistrez ce rapport.

## Modélisation du graphique {#modelizing-the-chart}

Une fois votre rapport enregistré, ceci doit s’afficher. Vous pouvez maintenant créer le graphique de votre rapport.

![](assets/s_ncs_user_report_wizard_021.png)

Le diagramme de construction du rapport est constitué d&#39;un enchaînement linéaire d&#39;activités.

![](assets/s_ncs_advuser_report_wizard_031.png)

Les activités sont reliées les unes aux autres par des transitions, représentées par des flèches.

![](assets/s_ncs_advuser_report_wizard_032.png)

Pour construire votre rapport, selon sa nature et son contexte d&#39;utilisation, vous devez identifier les éléments utiles et modéliser leur enchaînement logique.

1. Utilisez l’activité **[!UICONTROL Début]** pour matérialiser le premier traitement à effectuer afin de construire le rapport. Vous ne pouvez positionner qu’une seule activité de ce type dans un même rapport.

   Elle est obligatoire lorsque le diagramme contient une boucle.

1. Ajoutez une ou plusieurs activités **[!UICONTROL Requête]** pour collecter des données utiles à la création du rapport. Les données peuvent être collectées directement via une requête sur un schéma de la base de données, ou au travers d’une liste importée ou d’un cube existant.

   Pour plus dʼinformations, consultez la section [Collecte des données à analyser](../../reporting/using/collecting-data-to-analyze.md).

   Ces données seront affichées ou non dans le rapport, selon la configuration des pages.

1. Positionnez une ou plusieurs activités **[!UICONTROL Page]** pour définir la représentation graphique des données collectées. Vous pouvez y insérer des tableaux, graphiques et champs de saisie, et conditionner l’affichage d’une ou plusieurs pages, ou de certains éléments de la page. Le contenu affiché est entièrement configurable.

   Voir à ce sujet la section [Éléments statiques](#static-elements).

1. Utilisez une activité **[!UICONTROL Test]** pour définir des conditions d&#39;affichage ou d&#39;accès à certaines données.

   Voir à ce sujet la section [Conditionner l&#39;affichage d&#39;une page](../../reporting/using/defining-a-conditional-content.md#conditioning-page-display).

1. Au besoin, ajoutez des scripts personnalisés via l&#39;activité **[!UICONTROL Script]**, par exemple pour calculer le nom d&#39;un rapport, filtrer l&#39;affichage du résultat dans un contexte précis, etc.

   Voir à ce sujet la section [Activité Script](../../reporting/using/advanced-functionalities.md#script-activity).

1. Enfin, vous pouvez simplifier la lisibilité des rapports complexes en y insérant une ou plusieurs activités de type **[!UICONTROL Saut]**. Elles permettent de passer d’une activité à l’autre sans matérialiser la transition dans le rapport. L&#39;activité **[!UICONTROL Saut]** peut également être utilisée pour afficher un autre rapport.

   Voir à ce sujet la section [Activité Saut](../../reporting/using/advanced-functionalities.md#jump-activity).

Le mode d&#39;exécution d&#39;un rapport n&#39;est pas celui d&#39;un workflow. Typiquement, vous ne pouvez pas exécuter plusieurs branches en parallèle. Ainsi, un rapport construit comme suit ne sera pas opérationnel :

![](assets/reporting_graph_sample_ko.png)

Vous pouvez toutefois placer plusieurs branchements. Un seul d’entre eux sera exécuté :

![](assets/reporting_graph_sample_ok.png)

## Création d’une page {#creating-a-page}

Le contenu est paramétré au travers des activités positionnées dans le diagramme. Pour plus dʼinformations, consultez la section [Modélisation du graphique](#modelizing-the-chart).

Pour paramétrer chaque activité, double-cliquez sur son icône.

Le contenu affiché est défini dans les activités de type **Page**.

Un rapport peut contenir une ou plusieurs pages. Les pages sont créées à travers un éditeur dédié qui permet d’y insérer, dans une arborescence, des zones de saisie, des champs de sélection, des éléments statiques, des graphiques ou des tableaux. Les conteneurs vous aident à définir la disposition. Voir à ce sujet la section [Disposer les éléments](../../reporting/using/element-layout.md).

Pour ajouter un composant dans la page, utilisez les icônes situées dans la section gauche de la barre d&#39;outils.

![](assets/reporting_add_component_in_page.png)

Vous pouvez également cliquer avec le bouton droit sur le noeud dans lequel vous souhaitez l&#39;insérer et le choisir parmi ceux disponibles.

![](assets/s_ncs_advuser_report_wizard_09.png)

>[!CAUTION]
>
>Si le rapport est destiné à être exporté au format Excel, il est recommandé de ne pas utiliser de formatage complexe en HTML. Pour plus dʼinformations, consultez la section [Exportation dʼun rapport](../../reporting/using/actions-on-reports.md#exporting-a-report).

Une **[!UICONTROL Page]** peut contenir les éléments suivants :

* Des **[!UICONTROL Graphiques]** de type Histogramme, Secteurs, Courbes, etc.
* Des **[!UICONTROL Tableaux]** de type Tableau croisé dynamique, Liste avec groupement ou Répartition.
* Des **[!UICONTROL Contrôles de saisie]** de type Texte ou Nombre.
* Des **[!UICONTROL Contrôles de sélection]** de type Liste déroulante, Case à cocher, Bouton radio, Choix multiples, Dates ou Matrice.
* Des **[!UICONTROL Contrôles avancés]** de type Editeur de lien, Constante, Choix de dossier.
* Des **[!UICONTROL Éléments statiques]** de type Valeur, Lien, HTML, Image, etc.
* Des **[!UICONTROL Conteneurs]** pour assurer la mise en page des composants.

Le mode de configuration d’une page et de ses composants est présenté dans [cette section](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/content/web-forms/about-web-forms){target="_blank"} (documentation de Campaign v8).

La barre d&#39;outils vous permet d&#39;ajouter ou supprimer les contrôles et d&#39;organiser l&#39;ordre dans lequel ils doivent apparaître dans la ou les pages de votre rapport.

![](assets/s_ncs_advuser_report_wizard_08.png)

### Eléments statiques {#static-elements}

Les éléments statiques vous permettent d&#39;afficher des informations dans le rapport, des éléments graphiques ou des scripts, avec lequel l&#39;utilisateur n&#39;aura pas d&#39;interaction. Pour en savoir plus, consultez [cette section](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/content/web-forms/static-elements-in-a-web-form#inserting-html-content){target="_blank"} (documentation de Campaign v8).

![](assets/s_advuser_report_page_activity_03.png)

### Filtrage des informations dans un rapport {#filtering-information-in-a-report}

Les contrôles de saisie et de sélection permettent de filtrer les informations affichées dans le rapport. Pour plus d&#39;informations sur la mise en œuvre de ce type de filtrage, consultez [Options de filtrage dans les requêtes](../../reporting/using/collecting-data-to-analyze.md#filtering-options-in-the-queries).

Pour en savoir plus sur la création et la configuration des champs de saisie et des champs de sélection, consultez [cette section](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/content/web-forms/about-web-forms){target="_blank"} (documentation de Campaign v8).

Vous pouvez intégrer un ou plusieurs contrôles de saisie dans vos rapports. Ce type de contrôle vous permet de filtrer les informations affichées selon une valeur saisie.

![](assets/reporting_control_text.png)

Vous pouvez également intégrer un ou plusieurs contrôles de sélection dans vos rapports. Ce type de contrôle vous permet de filtrer les informations contenues dans le rapport selon la ou les valeurs sélectionnées, par exemple :

* via des boutons radio ou des cases à cocher :

  ![](assets/reporting_radio_buttons.png)

* via une liste déroulante :

  ![](assets/reporting_control_list.png)

* via un calendrier :

  ![](assets/reporting_control_date.png)

Enfin, vous pouvez intégrer un ou plusieurs contrôles avancés dans vos rapports. Ce type de contrôle vous permet d’insérer un lien, une constante ou de sélectionner un dossier.

Ici, vous pouvez filtrer les données du rapport pour n&#39;afficher que celles d&#39;un des dossiers de l&#39;arborescence :

![](assets/reporting_control_folder.png)
