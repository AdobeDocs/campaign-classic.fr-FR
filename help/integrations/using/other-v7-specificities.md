---
product: campaign
title: Autres spécificités de l'intégration v7
description: Découvrez ce qui s’applique uniquement aux déploiements On-premise et hybrides de Campaign v7 pour les intégrations également disponibles dans Campaign v8
feature: Integrations
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: 187621a5-98a5-4137-b448-3a17c1934003
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
  - id: e8d937ec-9046-41b5-834b-d22a624e0d37
    internal-label: Campaign overview
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 130c4ff598cebc007b35158b6f85310c3fc54609
workflow-type: tm+mt
source-wordcount: '1011'
ht-degree: 39%
---
# Autres spécificités de l&#39;intégration v7 {#other-v7-specificities}

Les intégrations suivantes sont communes à Campaign v7 et v8. Ils sont documentés dans la [documentation de Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/connect/integration){target="_blank"}. Cette page décrit ce qui s’applique uniquement aux déploiements on-premise et hybrides.

## Triggers Experience Cloud {#triggers}

Pour plus d’informations sur l’utilisation de cette fonctionnalité, consultez la [documentation de Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/connect/ac-triggers){target="_blank"}.

Voici les spécificités des déploiements on-premise et hybrides :

* Pour implémenter Experience Cloud Triggers, mettez à jour le type d’authentification du projet Developer Console dans le fichier de configuration **config-&lt;nom-instance>.xml**, puis exécutez un `config -reload` et redémarrez le processus en pipeline :

  ```
  <pipelined ... authType="imsJwtToken"  ... />
  ```

* Après avoir configuré l’option de pipeline, redémarrez le processus en pipeline pour que les modifications prennent effet :

  ```
  nlserver restart pipelined@instance
  ```

* Si le processus en pipeline échoue avec l’erreur « Aucune tâche ne correspond au masque pipelined@instance », votre version d’Adobe Campaign ne prend pas en charge le pipeline. Vérifiez si l’élément en pipeline est présent dans le fichier de configuration. Si ce n’est pas le cas, effectuez une mise à niveau vers Campaign 20.3 / Gold Standard 11 ou version ultérieure.
* Si le processus en pipeline échoue avec l’erreur « l’objet doit être une organisation ou un client valide », vérifiez que l’ID d’organisation (ImsOrgId) est défini dans le fichier **serverConf.xml**. Vérifiez également si un ID d’organisation vide dans le fichier de configuration de l’instance remplace l’ID par défaut. Si vous en trouvez un, supprimez-le.

## Adobe Experience Manager {#aem}

Pour plus d’informations sur l’utilisation de cette fonctionnalité, consultez la [documentation de Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/connect/ac-aem){target="_blank"}.

Voici les spécificités des déploiements on-premise et hybrides :

Nous vous recommandons vivement de créer une zone de sécurité dédiée à AEM. Pour plus d&#39;informations, consultez le [Guide d&#39;installation](../../installation/using/security-zones.md). Pour permettre à Adobe Experience Manager de se connecter à Adobe Campaign par le biais d&#39;un nom d&#39;utilisateur et d&#39;un mot de passe, ouvrez le fichier de configuration **serverConf.xml**, accédez à l&#39;attribut **allowUserPassword** de la zone de sécurité sélectionnée et définissez-le sur **true**.

## Assets {#assets}

Pour plus d’informations sur l’utilisation de cette fonctionnalité, consultez la [documentation de Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"}.

Voici les spécificités des déploiements on-premise et hybrides :

Dans le cadre d’un environnement Adobe Campaign on-premise, l’intégration à Assets n’est pas disponible, sauf si AEM Assets est également on-premise.

Les ressources partagées depuis Adobe Experience Cloud peuvent être utilisées dans vos emails et landing pages de la manière suivante :

1. Créez un email ou une landing page.

   Si vous utilisez des ressources provenant de la bibliothèque de ressources Adobe Experience Manager, utilisez un modèle de diffusion créé lors de la [configuration de l&#39;intégration](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/connect/configuring-access-to-assets#integrating-with-aem-assets){target="_blank"} (documentation de Campaign v8).

   Si vous ne disposez pas de modèle spécifique, assurez-vous que dans les **Propriétés** de la diffusion, le **[!UICONTROL Mode d&#39;édition du contenu]** (onglet **[!UICONTROL Avancé]**) est bien paramétré sur **DCE** et que le compte externe de type AEM que vous souhaitez utiliser pour accéder à votre bibliothèque de ressources AEM Assets est bien renseigné.

1. Dans la fenêtre d&#39;édition, sélectionnez l&#39;option d&#39;insertion d&#39;une image :

   * si vous utilisez le [mode d&#39;édition standard](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/emails/defining-the-email-content.html?lang=fr#adding-images){target="_blank"}, sélectionnez **[!UICONTROL Image]** > **[!UICONTROL Sélectionner une ressource partagée]**.

     ![](assets/dam_insert_image_standard.png)

   * Si vous utilisez le [mode d’édition avancé](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/content/editing-html-content/about-campaign-html-editor){target="_blank"} (documentation de Campaign v8) (DCE), accédez à un bloc d’image, puis, via le menu contextuel, sélectionnez **[!UICONTROL Sélectionner une ressource partagée]**.

     ![](assets/dam_insert_image_dce.png)

     >[!NOTE]
     >
     >Vous ne pouvez pas insérer d’images partagées depuis Adobe Campaign dans l’[accès web](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/new/campaign-ui#ui-access){target="_blank"} (documentation de Campaign v8) si vous utilisez le DCE.

1. Dans la fenêtre de sélection qui s&#39;ouvre, sélectionnez une image, puis validez.

   Les images disponibles proviennent soit de votre bibliothèque Adobe Experience Cloud, soit de votre bibliothèque AEM Assets, en fonction de la configuration de votre instance Adobe Campaign. Reportez-vous à la section [Configuration de l&#39;accès à Assets](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"} (documentation de Campaign v8) .

   ![](assets/dam_shared_image_selection.png)

>[!NOTE]
>
>Si vous utilisez l&#39;intégration avec Adobe Target, vous pouvez utiliser une image partagée comme image par défaut. Consultez [cette page](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/connect/ac-at){target="_blank"} (documentation de Campaign v8).

## Adobe Target {#target}

Pour plus d’informations sur l’utilisation de cette fonctionnalité, consultez la [documentation de Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/connect/ac-at){target="_blank"}.

Voici les spécificités des déploiements on-premise et hybrides :

En tant que client hébergé ou hybride, contactez votre représentant Adobe pour configurer l’intégration à Adobe Target. Les étapes ci-dessous s’appliquent uniquement aux clients On-Premise .

Cette intégration requiert les éléments suivants :

* [!DNL Adobe CX Enterprise] et les organisations Adobe Target
* un &quot;rawbox&quot; Adobe Target défini afin d&#39;établir la connexion avec Adobe Campaign

Pour configurer cette intégration dans Adobe Campaign, procédez comme suit :

1. Installez le package intégré **[!UICONTROL Intégration à Adobe Experience Cloud]**. [En savoir plus](../../platform/using/working-with-data-packages.md#installing-a-standard-package)

   Ce package vous donne accès aux ressources partagées via le gestionnaire de ressources numériques.

1. Activez la connexion via IMS (service de connexion Adobe ID) pour utiliser des images partagées via Adobe Experience Cloud dans vos e-mails. [En savoir plus](../../integrations/using/about-adobe-id.md)
1. Accédez à **[!UICONTROL Administration > Plateforme > Options]** pour configurer les options de serveur et d’organisation (client) pour Adobe Target :

   ![](assets/tar_options.png)

   * **[!UICONTROL TNT_EdgeServer]** : serveur Adobe Target utilisé pour l&#39;intégration. Cette option est déjà sélectionnée par défaut. Cette valeur correspond au **[!UICONTROL Server Domain]** Adobe Target, suivie de la valeur **/m2**. Par exemple : **tt.omtrdc.net/m2**.
   * **[!UICONTROL TNT_TenantName]** : nom de l’organisation Adobe Target. Cette valeur correspond au nom du **[!UICONTROL Client Adobe Target]**.

>[!CAUTION]
>
>Pour les architectures hybrides et hébergées, ces options doivent être définies sur tous les serveurs, y compris le [serveur de midsourcing](../../installation/using/mid-sourcing-server.md) et l&#39;[instance d&#39;exécution](../../message-center/using/configuring-instances.md#execution-instance).

## Partage d’audiences {#audience-sharing}

Pour plus d’informations sur l’utilisation de cette fonctionnalité, consultez la [documentation de Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences){target="_blank"}.

Voici les spécificités des déploiements on-premise et hybrides :

Avant d’envoyer une demande à Adobe pour l’intégration du partage d’audience, assurez-vous qu’Adobe Identity Management System (IMS) est activé sur votre système. [En savoir plus](../../integrations/using/about-adobe-id.md).
