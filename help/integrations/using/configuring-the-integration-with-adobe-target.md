---
product: campaign
title: Configurer l’intégration à Adobe Target
description: Découvrez comment configurer l’intégration à Adobe Target.
feature: Target Integration
audience: integrations
content-type: reference
topic-tags: adobe-target
exl-id: ae8c680f-52a6-4d00-91cd-44d1c3807546
TQID: 'https://experienceleague.adobe.com/k6TljRgymSefOITPaogJdR7HOrl1BnnZm9jbkemrcyg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1b8805ac952da110858c88fc2c252aece69ad2bf
workflow-type: tm+mt
source-wordcount: '209'
ht-degree: 98%
---
# Configuration de l’intégration à Adobe Target{#configuring-the-integration-with-adobe-target}




>[!CAUTION]
>
> Si vous êtes client hébergé ou hybride, contactez votre représentant Adobe pour configurer cette intégration. Les étapes ci-dessous s’appliquent uniquement aux clients on-premise.

Cette intégration requiert les éléments suivants :

* [!DNL Adobe CX Enterprise] et les organisations Adobe Target
* un &quot;rawbox&quot; Adobe Target défini afin d&#39;établir la connexion avec Adobe Campaign

Pour configurer cette intégration dans Adobe Campaign, procédez comme suit :

1. Installez le package intégré **[!UICONTROL Intégration à Adobe Experience Cloud]**. [En savoir plus](../../platform/using/working-with-data-packages.md#importing-packages)

   Ce package vous donne accès aux ressources partagées via le gestionnaire de ressources numériques.

1. Activez la connexion via IMS (service de connexion Adobe ID) pour utiliser des images partagées via Adobe Experience Cloud dans vos e-mails. [En savoir plus](../../integrations/using/about-adobe-id.md)
1. Accédez à **[!UICONTROL Administration > Plateforme > Options]** pour configurer les options de serveur et d’organisation (client) pour Adobe Target :

   ![](assets/tar_options.png)

   * **[!UICONTROL TNT_EdgeServer]** : serveur Adobe Target utilisé pour l’intégration. Cette option est déjà sélectionnée par défaut. Cette valeur correspond au **[!UICONTROL Server Domain]** Adobe Target, suivie de la valeur **/m2**. Par exemple : **tt.omtrdc.net/m2**.
   * **[!UICONTROL TNT_TenantName]** : nom de l&#39;organisation Adobe Target. Cette valeur correspond au nom du **[!UICONTROL Client Adobe Target]**.


>[!CAUTION]
>
>Pour les architectures hybrides et hébergées, ces options doivent être définies sur tous les serveurs, y compris le [serveur de midsourcing](../../installation/using/mid-sourcing-server.md) et l&#39;[instance d&#39;exécution](../../message-center/using/configuring-instances.md#execution-instance).