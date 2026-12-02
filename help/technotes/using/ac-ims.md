---
title: Migrer vers le système de gestion des identités (IMS) Adobe
description: Découvrez comment migrer votre processus d’authentification vers le système de gestion des identités (IMS) Adobe.
exl-id: 84853dbe-8b6f-4875-b29a-c1b755423a3c
TQID: 'https://experienceleague.adobe.com/DKwv-rLrgm0ce9cycT1QMtBgQP-2pnMNhqHlH1xJWvo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 1b8805ac952da110858c88fc2c252aece69ad2bf
workflow-type: ht
source-wordcount: '476'
ht-degree: 100%
---
# Migrer vers le système de gestion des identités (IMS) Adobe {#migrate-to-ims}

Dans le cadre de ses efforts constants pour renforcer la sécurité et le processus d’authentification, Adobe Campaign recommande vivement de migrer le mode d’authentification de l’utilisateur final ou de l’utilisatrice finale et de passer de l’authentification native par nom d’utilisateur ou d’utilisatrice/mot de passe au [système de gestion des identités (IMS) Adobe](https://helpx.adobe.com/fr/enterprise/using/identity.html){target="_blank"}.

De plus, l’application cliente Adobe Campaign appelle désormais les API Campaign directement à l’aide du jeton de compte technique IMS. Vous devez migrer vos opérateurs et opératrices techniques vers Adobe Developer Console.

>[!CAUTION]
>
>Cette modification s’applique déjà à Campaign Classic v7 et sera **obligatoire** pour migrer vers Campaign v8. L’authentification native par nom d’utilisateur ou d’utilisatrice/mot de passe n’est pas autorisée dans Campaign v8. **Adobe recommande d’effectuer cette migration dans Campaign v7.3.5 afin de pouvoir migrer en douceur vers Campaign v8.**
>

## Étapes de migration {#ims-steps}

La migration vers le [système de gestion des identités (IMS) Adobe](https://helpx.adobe.com/fr/enterprise/using/identity.html){target="_blank"} est un impératif de sécurité pour rendre vos environnements sécurisés et normalisés. En effet, la plupart des autres solutions et applications [!DNL Adobe CX Enterprise] sont déjà sur IMS.

Adobe vous aide dans cet effort de migration. Vous trouverez le contexte détaillé et les instructions étape par étape dans les articles ci-dessous.

* La migration pour l’authentification des utilisateurs et des utilisatrices finaux est détaillée sur [cette page](migrate-users-to-ims.md).
* La migration pour l’authentification des opérateurs et des opératrices techniques est détaillée sur [cette page](ims-migration.md).
* À compter de Campaign v7.4.1, activez les restrictions de l’interface d’utilisation et de l’API pour supprimer les options et les fonctionnalités spécifiques à l’authentification native, comme décrit sur [cette page](impact-ims-migration.md).


## Versions compatibles avec la migration IMS {#ims-versions}

La mise à niveau de votre environnement vers l’une des versions de produit suivantes est une condition préalable à cette migration :

* Campaign v7.4.1 (recommandé)
* Campaign v7.3.5
* Campaign v7.3.3.IMS
* Campaign v7.3.2.IMS

Ces versions de Campaign sont présentées dans la section [Notes de mise à jour](../../rn/using/latest-release.md).

## Forum aux questions {#ims-migration-faq}

### Quand puis-je démarrer la migration ? {#ims-migration-start}

Il est recommandé, lors de la migration vers le [système de gestion des identités (IMS) Adobe](https://helpx.adobe.com/fr/enterprise/using/identity.html){target="_blank"}, de mettre à niveau votre environnement vers Campaign Classic v7.4.1 (ou une [version compatible avec la migration IMS](#ims-versions)).

Vous pouvez démarrer la migration IMS sur votre environnement d’évaluation une fois qu’il a été mis à niveau vers la dernière version, puis planifier en conséquence l’environnement de production.

### Que se passe-t-il après la mise à niveau de version vers Campaign Classic v7.4.1 ? {#ims-migration-after-upgrade}

Une fois vos environnements mis à niveau vers Campaign Classic v7.4.1 (ou une [version compatible avec la migration IMS](#ims-versions)), vous pouvez commencer votre transition vers le [système de gestion des identités (IMS) Adobe](https://helpx.adobe.com/fr/enterprise/using/identity.html){target="_blank"}.

### Quand la migration est-elle terminée ? {#ims-migration-end}

Une fois la migration des utilisateurs et des utilisatrices finaux et la migration des opérateurs et des opératrices techniques vers le système de gestion des identités (IMS) Adobe terminée, vous devez mettre à jour votre environnement pour supprimer les options spécifiques à l’authentification native et qui ne sont plus applicables à l’authentification IMS. Cette mise à jour est disponible uniquement à partir de Campaign v7.4.1. [En savoir plus](impact-ims-migration.md)



## Liens utiles {#ims-useful-links}

* [Migration des utilisateurs et des utilisatrices finaux vers IMS](migrate-users-to-ims.md)
* [Migration des opérateurs et des opératrices techniques vers Adobe Developer Console](ims-migration.md)
* [Dernières notes de mise à jour d’Adobe Campaign Classic v7](../../rn/using/latest-release.md)
* [Présentation du système de gestion des identités (IMS) Adobe](https://helpx.adobe.com/fr/enterprise/using/identity.html){target="_blank"}
