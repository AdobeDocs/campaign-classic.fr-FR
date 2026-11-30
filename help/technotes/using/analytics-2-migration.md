---
product: campaign
title: Migrer vers l’API Adobe Analytics 2.0
description: Campaign Classic - Guide de migration de l’API Adobe Analytics 2.0
feature: Technote, Analytics Integration
hide: true
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: ab81f6c3-9317-564f-af92-6670a8784294
    internal-label: Technote
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '925'
ht-degree: 100%
---
# Migrer vers l’API Adobe Analytics 2.0 {#analytics-2-migration}

Les API d’Adobe Analytics 1.4 [arrivent en fin de vie](https://developer.adobe.com/analytics-apis/docs/1.4/guides/eol){target="_blank"}. Le [connecteur Web Analytics](../../integrations/using/gs-aa.md) qui relie votre instance Campaign à Adobe Analytics repose sur ces API. Vous devez donc effectuer une mise à niveau vers une version qui utilise les nouvelles API Analytics 2.0 pour que l’intégration continue de fonctionner.

>[!CAUTION]
>
>La mise à niveau réimporte les deux workflows techniques intégrés qui alimentent le connecteur, [!UICONTROL webAnalyticsSendMetrics] et [!UICONTROL webAnalyticsGetWebEvents] (consultez la [référence des workflows Web Analytics](https://experienceleague.adobe.com/fr/docs/campaign/automation/workflows/introduction/wf-type/technical-workflows){target="_blank"} (documentation de Campaign v8) pour connaître le rôle de chacun). Toute personnalisation effectuée en plus de ces workflows est remplacée par la réimportation. Évitez de modifier directement ces workflows intégrés : créez plutôt votre personnalisation dans un workflow personnalisé distinct, de sorte que les futures mises à niveau ne la remplacent pas. La mise à niveau met également à jour les fichiers JavaScript Analytics intégrés : si l’un de vos workflows personnalisés fait référence à ces fichiers, il cessera de fonctionner et devra être adapté au nouveau code.

## Cela vous concerne-t-il ? {#are-you-impacted}

Cela vous concerne si votre instance utilise le compte externe [!UICONTROL Web Analytics] pour l’un des éléments suivants :

* Envoi des indicateurs et des attributs des campagnes par e-mail à Adobe Analytics en tant que mesures.
* Envoi de données de classification à Adobe Analytics.
* Flux de remarketing (identification des contacts convertis après une campagne).
* Un compte externe [!UICONTROL Web Analytics] que vous prévoyez de configurer pour la première fois.

Vous ne savez pas laquelle de ces propositions s’applique à vous ? Vérifiez quels workflows techniques ci-dessus sont actifs sur votre instance et passez en revue la configuration de votre compte externe [!UICONTROL Web Analytics] dans [!UICONTROL Administration > Plateforme > Comptes externes] (consultez [Compte externe Web Analytics](../../installation/using/external-accounts.md#web-analytics-external-account)).

## Comment migrer {#how-to-migrate}

Si vous vous trouvez sur une instance **hébergée par Adobe**, Adobe gère l’approvisionnement SFTP, la liste autorisée d’adresses IP et la configuration des clés pour vous dans le cadre de la mise à niveau. Vous ne devez valider vos cas d’utilisation qu’une fois la nouvelle version activée.

Si vous utilisez un déploiement **on-premise ou hybride**, procédez comme suit.

1. [Mettez à niveau votre environnement Campaign](../../production/using/build-upgrade.md) vers une version qui inclut les modifications d’Adobe Analytics 2.0. Vous pouvez confirmer la version que vous exécutez à partir de [!UICONTROL Aide > À propos…] (consultez [Comment vérifier votre version de Campaign](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version)).
1. Vérifiez lesquels des cas d’utilisation ci-dessus s’appliquent à votre instance, puisque l’étape suivante en dépend.
1. Si vous utilisez le flux de remarketing, le workflow [!UICONTROL webAnalyticsFindConverted] nécessite un canal SFTP dédié pour échanger des données avec Adobe Analytics 2.0. Configurez-le comme suit ; sinon, passez à l’étape suivante.
   1. Fournissez un serveur SFTP pour l’instance à l’aide de l’authentification par clé, en suivant les mêmes [bonnes pratiques d’utilisation du serveur SFTP](../../platform/using/import-and-export-data.md) que celles que vous appliquez à toute autre intégration SFTP externe. Adobe fournit un [exemple de script de configuration SFTP](https://experience.adobe.com/#/downloads/content/software-distribution/en/campaign.html?package=/content/software-distribution/en/details.html/content/dam/campaign/public/setup_sftp.zip){target="_blank"} pour vous aider à commencer.
   1. Enregistrez les détails de connexion de ce serveur dans Adobe Analytics en exécutant le script fourni avec le nouveau build :

      ```
      nlserver javascript -instance:<instance_name> -arg:host=<sftp_host_url>#user=<sftp_user> -file <path_to_the_file>/aaremarketingLocation.js
      ```

      Exemple:

      ```
      nlserver javascript -instance:test_mkt_stage2 -arg:host=test-mkt-stage1.campaign.adobe.com#user=test -file ./nl6/datakit/nms/eng/js/aaremarketingLocation.js
      ```

   1. Ajoutez Adobe Analytics à la liste d’autorisation de votre serveur SFTP, car les exportations de remarketing ne sont jamais lancées qu’à partir d’un ensemble fixe de plages d’adresses IP Adobe :
      * [Recherchez les adresses IP actuelles de la collecte de données Adobe Analytics](https://experienceleague.adobe.com/fr/docs/core-services/interface/data-collection/ip-addresses){target="_blank"} et ajoutez-les à la liste d’autorisation de votre serveur SFTP. Les exportations d’Analytics basées sur FTP (y compris les flux de données) proviennent uniquement des adresses IPv4 des régions de Londres, de l’Oregon et de Singapour.
      * [Récupérez la clé publique Adobe Analytics](https://experienceleague.adobe.com/fr/docs/experience-cloud-kcs/kbarticles/ka-16444){target="_blank"} et ajoutez-la au fichier `authorized_keys` sur votre serveur SFTP afin qu’Analytics puisse s’authentifier.
1. Activez l’indicateur de fonctionnalité `FEATUREFLAG_USE_ANALYTICS_20_API` sur votre instance en créant ou en définissant la `longvalue` de l’option sur `1` dans [!UICONTROL xtkOption], sous **[!UICONTROL Administration] > [!UICONTROL Plateforme] > [!UICONTROL Options]** dans l’arborescence de l’explorateur Campaign. Cette étape est requise quel que soit le cas d’utilisation ci-dessus qui vous concerne.
1. Validez la migration en réalisant chaque cas d’utilisation qui s’applique à votre instance (envoyez une campagne de test, vérifiez que les indicateurs arrivent dans Analytics et confirmez les données de remarketing, le cas échéant) avant de mettre hors service toute ancienne connectivité.

## Configuration d’un nouveau compte externe Web Analytics {#setting-up-a-new-web-analytics-external-account}

Les éléments suivants s’appliquent que votre instance soit hébergée par Adobe ou soit on-premise/hybride.

Si vous configurez le compte externe [!UICONTROL Web Analytics] pour la première fois, plutôt que de migrer un compte existant, suivez les [étapes de configuration du compte externe](../../installation/using/external-accounts.md#web-analytics-external-account) et le [guide de prise en main du connecteur](../../integrations/using/gs-aa.md).

Dans la mesure où Analytics 2.0 introduit une nouvelle gestion des classifications, vous devez également créer un ensemble de classifications dans Adobe Analytics avant que votre compte externe puisse récupérer les données de classification de votre suite de rapports. Il s’agit d’une nouvelle étape : créez-la après la configuration de vos variables de conversion et événements de succès, et avant la configuration du compte externe dans Campaign.

Pour créer votre ensemble de classifications :

1. Dans la barre de menu supérieure [!DNL Adobe Analytics], sélectionnez **[!UICONTROL Composants]** > **[!UICONTROL Ensembles de classifications]**, puis cliquez sur **[!UICONTROL Nouveau]**.

   ![](assets/analytics-classification-set-menu.png)

1. Dans la boîte de dialogue **[!UICONTROL Ajouter un nouvel ensemble de classifications]** :

   ![](assets/analytics-classification-set-dialog.png)

   * Saisissez un **[!UICONTROL Nom]** pour l’ensemble de classifications.
   * Définissez le **[!UICONTROL Type]** sur **[!UICONTROL Principal]**.
   * Dans **[!UICONTROL Notifications de traitement]**, choisissez les personnes à avertir de la réussite ou de l’échec des traitements de l’ensemble de classification et indiquez les adresses e-mail correspondantes.
   * Dans **[!UICONTROL Abonnements]**, sélectionnez votre suite de rapports et la variable de conversion que vous avez créée pour le nom de la campagne interne à l’étape précédente.

1. Cliquez sur **[!UICONTROL Enregistrer]**.

Cet ensemble de classifications sera automatiquement découvert par Campaign lorsque vous configurerez votre compte externe à l’étape suivante. Pour plus d’informations sur les ensembles de classification, consultez la [documentation Adobe Analytics](https://experienceleague.adobe.com/fr/docs/analytics/components/classifications/sets/create-set){target="_blank"}.

## Vous avez besoin d’aide ? {#need-help}

Si vous rencontrez des problèmes lors de la migration, contactez l’[assistance clientèle Adobe](https://helpx.adobe.com/fr/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html){target="_blank"}.
