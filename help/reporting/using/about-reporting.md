---
product: campaign
title: Commencer avec les rapports
description: Découvrez les rapports dans Campaign Classic v7 et découvrez les pages communes à Campaign v7 et v8
feature: Reporting, Monitoring
exl-id: 5c0f1a52-3d4e-4b7a-9a59-6f1b2c8d7e41
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: cfda811a-e413-43a4-adf0-7370888f5cfc
    internal-label: Customize reports
  - id: afe938ea-bc18-44a4-a3fb-03e1031466cb
    internal-label: Cubes and multidimensional analysis
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
source-git-commit: 64e07f44352a5e0f6463e61cd3352c2193e553f3
workflow-type: tm+mt
source-wordcount: '616'
ht-degree: 24%
---
# Commencer avec les rapports {#reporting-overview}

>[!NOTE]
>
>Dans le cadre de la transition de Campaign v7 vers v8, la documentation de Campaign Classic a été rationalisé et réorganisé. Les fonctionnalités communes sont désormais disponibles exclusivement dans le jeu de documentation de Campaign v8. Pour en savoir plus sur le reporting, consultez la [documentation de Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target=_blank}.
>
>[![image](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}

Adobe Campaign vous permet de produire des statistiques sur les données de votre base de données à l’aide de rapports intégrés, d’analyses descriptives, de rapports personnalisés et de cubes. La plupart de ces fonctionnalités sont communes à Campaign v7 et v8 : elles sont documentées dans la documentation de Campaign v8. Cette page les répertorie. Il présente également ce qui est spécifique à Campaign Classic v7.

## Reporting dans Campaign v7 et v8 {#v8-documentation}

* [Prise en main des rapports](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"} : les outils de création de rapports et les rapports intégrés.
* [rapports natifs](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports){target="_blank"} : comment y accéder et [rapports globaux](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/analytics/reports/ac-reports/global-reports){target="_blank"} et [rapports de diffusion](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/analytics/reports/ac-reports/delivery-reports){target="_blank"}.
* [Bonnes pratiques relatives aux rapports](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/analytics/reports/best-practices){target="_blank"} : analysez vos besoins et optimisez la conception de vos rapports.
* [Analyser les populations](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/analytics/reports/analyzing-populations/about-descriptive-analysis){target="_blank"} : créez des rapports d&#39;analyse descriptifs avec l&#39;assistant, gérez-les et utilisez-les.
* [Créer de nouveaux rapports](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/analytics/reports/custom-reports){target="_blank"} : étapes clés pour créer un rapport personnalisé, puis [créer un rapport](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/analytics/reports/creating-new-reports/creating-a-new-report){target="_blank"}, collecter des données, des tableaux, des graphiques, la disposition, le contenu conditionnel, les fonctionnalités avancées, les propriétés, l’accès et les actions.
* [Prise en main des cubes](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/analytics/reports/cubes/gs-cubes){target="_blank"} : créez des cubes et des indicateurs, et utilisez des tableaux croisés dynamiques pour explorer les données.

## Spécificités de reporting dans Campaign v7 {#v7-specificities}

### Volumes {#volumes}

* Lors de l’utilisation du module Marketing Analytics , les données de rapport ne doivent pas dépasser 10 millions de lignes.
* Les rapports basés sur les cubes ne peuvent être utilisés que comme norme pour les volumes de données inférieurs à 5 millions de lignes de faits.

>[!CAUTION]
>
>**Marketing Analytics** est un module d’Adobe Campaign. Elle doit être installée sur votre instance afin que vous puissiez utiliser les cubes et les tableaux croisés dynamiques.

### Taux de diffusion des e-mails {#delivery-rates}

Dans Campaign v7, le taux de **Succès** d&#39;une diffusion email évolue comme suit :

* Lorsque le message est relayé au MTA, le taux commence à 100 % et le journal est **Envoyé**.
* Lorsqu&#39;un hard bounce est signalé, le taux diminue et le journal est **En échec**.
* Lorsqu&#39;un rebond temporaire est signalé, le taux ne change pas immédiatement et le journal est **Envoyé**.
* Lorsque la reprise d’un rebond temporaire réussit, le taux ne change pas et le journal est **Envoyé**.
* Lorsque la nouvelle tentative échoue, le taux diminue et le journal est **En échec**.

Dans Campaign v8, le calcul est différent lorsque les commentaires par e-mail sont gérés par le service de retour d&#39;e-mail (EFS - Email Feedback Service). En savoir plus sur [L’actualisation des données et les taux de diffusion des e-mails](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports#data-freshness){target="_blank"}.

### Actualisation des données {#data-freshness}

Dans Campaign v7, la diffusion est exécutée sur l’instance Marketing, ce qui permet un retour plus rapide des commentaires du MTA. Dans Campaign v8, les logs de diffusion sont copiés de l’instance de mid-sourcing vers l’instance marketing toutes les heures et les compteurs sont mis à jour toutes les 10 minutes.
