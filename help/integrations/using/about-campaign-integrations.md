---
product: campaign
title: À propos des intégrations de Campaign
description: Utilisez d'autres solutions Adobe et combinez leurs différentes fonctionnalités avec Campaign.
feature: Overview
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: ceb584da-bc97-4b71-9499-59df5e6d10c3
TQID: 'https://experienceleague.adobe.com/PUFoWjnwax8oHM3dH-FJDH7b26p4qNBMaJfm2qWGNz0'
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
source-git-commit: 503b0c03759c7ca69626252699555a1c7724c324
workflow-type: tm+mt
source-wordcount: '925'
ht-degree: 84%
---
# Commencer avec les intégrations Adobe Campaign {#about-campaign-integrations}

[!DNL Adobe CX Enterprise] est un ensemble exhaustif de solutions intégrées haut de gamme reposant sur une plateforme de données commune, disposant d’un ensemble commun de puissantes solutions et applications.

Découvrez-en davantage sur les intégrations fonctionnelles disponibles entre Adobe Campaign et d’autres solutions [!DNL CX Enterprise] sur [cette page](https://experienceleague.adobe.com/fr/docs/core-services/interface/administration/integrations){_blank}.

La liste complète des solutions et des applications Adobe pouvant être intégrées à Adobe Campaign, ainsi que la documentation associée, sont disponibles dans [cette section](#experience-cloud-integrations).

>[!NOTE]
>
>Dans le cadre de la transition de Campaign v7 vers v8, la documentation de Campaign Classic a été rationalisé et réorganisé. Les fonctionnalités communes sont désormais disponibles exclusivement dans le jeu de documentation de Campaign v8. Pour en savoir plus sur la connexion de vos solutions à Campaign, consultez la [documentation de Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/connect/integration){target=_blank}.
>
>[![image](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/connect/integration){target="_blank"}

>[!CAUTION]
>
>Ces intégrations nécessitent l’implémentation du système de gestion des identités (IMS) Adobe afin de se connecter via un Adobe ID. [En savoir plus dans cette page](../../integrations/using/about-adobe-id.md).
>

## Liaison des solutions {#working-with-experience-cloud-solutions}

Plusieurs solutions peuvent être liées à [!DNL CX Enterprise]. L’**organisation** est l’entité client qui permet à un administrateur ou une administratrice de configurer des groupes, des utilisateurs et des utilisatrices, et de contrôler l’authentification unique dans [!DNL CX Enterprise]. L’organisation joue le rôle d’une société de connexion qui couvre tous les produits et solutions [!DNL CX Enterprise]. L&#39;organisation correspond le plus souvent au nom de votre société. Toutefois, une société peut détenir plusieurs organisations.

La gestion des organisations et la liaison de comptes [!DNL CX Enterprise] sont détaillées sur le [portail d’aide Adobe Marketing Cloud](https://experienceleague.adobe.com/fr/docs/core-services/interface/administration/organizations){_blank}.

## Gestion des identités et des cookies {#id-and-cookies}

Lors de l’installation d’Adobe Campaign ou de l’intégration d’une installation existante avec [!DNL CX Enterprise], le [Service d’identités d’Adobe Experience Cloud](https://experienceleague.adobe.com/fr/docs/id-service/using/home){_blank} est activé. Ce service remplace le cookie permanent utilisé en premier lieu par Adobe Campaign pour ses fonctionnalités de tracking.

Le Service d’identités d’Adobe Experience Cloud fournit un identifiant universel et permanent qui identifie vos visiteurs et visiteuses dans toutes les solutions [!DNL CX Enterprise].

Un ID de visiteur unique sera attribué aux logs de tracking qui génèrent des destinataires. Cet ID sera enregistré dans le champ **[!UICONTROL UUID du demandeur (@sourceID)]** de la table **[!UICONTROL nms:trackingLogRcp]**. **Les données de tracking des destinataires qui existaient avant la mise en œuvre du service d’identification des visiteurs ne seront donc plus utilisables**.

L’identifiant sera ensuite reconnu par les autres solutions [!DNL CX Enterprise] partageant le même CNAME. [En savoir plus](https://experienceleague.adobe.com/fr/docs/id-service/using/reference/analytics-reference/cname){_blank}.

## Intégrations [!DNL CX Enterprise] {#experience-cloud-integrations}

Les tableaux suivants donnent accès à la documentation disponible sur l&#39;intégration [!DNL CX Enterprise].

### Intégrations communes aux v7 et v8 {#v8-documentation}

Ces intégrations sont communes à Campaign v7 et v8. Ils ne sont documentés que dans la documentation de Campaign v8. Les informations qui s’appliquent uniquement aux déploiements on-premise et hybrides sont disponibles dans les pages liées dans le tableau.

<table> 
 <thead> 
  <tr> 
   <th> Solutions et applications<br /> </th> 
   <th> Cas pratiques<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Adobe Experience Manager</strong><br /> </td> 
   <td> Configurez cette intégration pour créer des contenus d’e-mails ou des formulaires mappés à la base de données d’Adobe Campaign directement dans <strong>Adobe Experience Manager</strong>.<br /> <p><a href="https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/connect/ac-aem" target="_blank">En savoir plus</a> sur l'intégration Adobe Campaign - Adobe Experience Manager. Consultez également les <a href="other-v7-specificities.md#aem">informations spécifiques aux environnements on-premise et hybrides</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Target</strong><br /> </td> 
   <td> Configurez cette intégration pour insérer des images calculées dynamiquement par <strong>Adobe Target</strong> au moment de l’ouverture d’un e-mail créé et envoyé via Adobe Campaign.<br /> <p><a href="https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/connect/ac-at" target="_blank">En savoir plus</a> sur l’intégration Adobe Campaign - Adobe Target. Consultez également les <a href="other-v7-specificities.md#target">informations spécifiques aux environnements on-premise et hybrides</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Audience Manager</strong><br /> </td> 
   <td> Configurez cette intégration pour partager des audiences entre les applications et les solutions CX Enterprise que vous utilisez.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences" target="_blank">En savoir plus</a> sur les intégrations Adobe Campaign - Adobe Audience Manager. Consultez également les <a href="other-v7-specificities.md#audience-sharing">informations spécifiques aux environnements on-premise et hybrides</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Assets</strong><br /> </td> 
   <td> Configurez cette intégration pour insérer des ressources issues de votre bibliothèque CX Enterprise dans des e-mails et des pages de destination créés dans Adobe Campaign.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">En savoir plus</a> sur l'intégration Adobe Campaign - Assets. Consultez également les <a href="other-v7-specificities.md#assets">informations spécifiques aux environnements on-premise et hybrides</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>AEM Assets</strong><br /> </td> 
   <td> Configurez cette intégration pour insérer des ressources issues de votre bibliothèque <strong>AEM Assets</strong> dans des e-mails et des landing pages créés dans Adobe Campaign.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">En savoir plus</a> sur l'intégration Adobe Campaign - AEM Assets. Consultez également les <a href="other-v7-specificities.md#assets">informations spécifiques aux environnements on-premise et hybrides</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Triggers Experience Cloud</strong><br /> </td> 
   <td> Configurez l’intégration entre <strong>Adobe Experience Cloud Triggers</strong> et Adobe Campaign pour envoyer des e-mails personnalisés à vos clientes et à vos clients en réaction à des comportements spécifiques faisant l’objet d’un suivi sur votre site web à l’aide d’Adobe Analytics.<br /> <p><a href="https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/connect/ac-triggers" target="_blank">En savoir plus</a> sur l’intégration Adobe Campaign - Triggers Experience Cloud. Consultez également les <a href="other-v7-specificities.md#triggers">informations spécifiques aux environnements on-premise et hybrides</a>.</p><br /> </td> 
  </tr> 
 </tbody> 
</table>

### Intégrations V7 {#v7-documentation}

<table> 
 <thead> 
  <tr> 
   <th> Solutions et applications<br /> </th> 
   <th> Cas pratiques<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Plateforme de données clientes Adobe en temps réel (RTCDP)</strong><br /> </td> 
   <td> Configurez l’intégration entre Adobe Campaign et Adobe Real-Time Customer Data Platform (RTCDP) pour partager des données de segments et importer des audiences dans Adobe Campaign.<br /> <p><a href="../../integrations/using/get-started-sources-destinations.md">En savoir plus</a> sur l'intégration de Campaign et d'Adobe Real-time Customer Data Platform.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Système de gestion des identités (IMS) Adobe - Adobe ID</strong><br /> </td> 
   <td> Configurez Adobe IMS pour vous connecter à Adobe Campaign avec le même Adobe ID que pour les autres solutions CX Enterprise<br />. La connexion avec un Adobe ID est nécessaire pour pouvoir utiliser certaines fonctionnalités liées aux intégrations CX Enterprise<br />. <p><a href="../../integrations/using/about-adobe-id.md">En savoir plus</a> sur l'implémentation d'Adobe ID avec Adobe Campaign.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Connecteur Adobe Analytics</strong><br /> </td> 
   <td> Configurez cette intégration pour permettre à Adobe Campaign et à Adobe Analytics d’interagir par le biais de segments portant sur le comportement des utilisateurs et des utilisatrices faisant suite à une campagne par e-mail. Réciproquement, elle envoie des indicateurs et des attributs de campagnes par e-mail diffusées par Adobe Campaign à Adobe Analytics.<br /> <p><a href="../../integrations/using/gs-aa.md">En savoir plus</a> sur l'intégration Adobe Campaign - Analytics Connector.</p><br /> </td> 
  </tr> 
 </tbody> 
</table>
