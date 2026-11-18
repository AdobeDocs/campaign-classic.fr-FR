---
product: campaign
title: Dernière version
description: Notes de mise à jour de la dernière version de Campaign Classic v7
feature: Release Notes
role: User
level: Beginner
exl-id: d65869ca-a785-4327-8e8d-791c28e4696c
TQID: 'https://experienceleague.adobe.com/Xq9y8r6xU-hypq1Eeo9ijaiGng7qqkWVqiCXW5fYx2c'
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
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 8d0251fca564105652db7015893d93c5429e0c43
workflow-type: tm+mt
source-wordcount: '1645'
ht-degree: 98%
---
# Dernière version {#latest-release}

Cette page répertorie les nouvelles fonctionnalités, les améliorations et les correctifs apportés à la **dernière version de Campaign Classic v7**. Chaque nouvelle build est fournie avec un statut matérialisé par une couleur. En savoir plus sur les statuts de build de Campaign Classic v7 dans [cette page](rn-overview.md).

## Version 7.4.5 {#release-7-4-5}

### Build 9421 {#build-9421}

[!BADGE Disponibilité générale]{type=Positive url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=fr#rn-statuses" tooltip="Disponibilité générale"}

_18 Novembre 2026_

#### Améliorations de la sécurité {#security-7-4-5-9421}

Adobe a publié des mises à jour de sécurité pour Adobe Campaign Classic qui traitent des vulnérabilités critiques. Nous encourageons les clientes et clients disposant de déploiements on-premise et hybrides à installer les mises à jour dès que possible. Les instances hébergées par Adobe ont déjà été corrigées et ne nécessitent aucune action de la part du client ou de la cliente.

Un redémarrage du serveur Adobe Campaign (nlserver) est nécessaire pour charger le build et terminer le déploiement. Le correctif est actif par défaut après le redémarrage.

### Build 9420 {#build-9420}

[!BADGE Obsolète]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=fr#rn-statuses" tooltip="Obsolète"}

_15 octobre 2026_

#### Correctifs {#fixes-7-4-5}

* Correction d’un problème en raison duquel le compte externe Analytics pouvait échouer avec une erreur « Gone » (410). (NEO-99019)
* Correction d’un problème en raison duquel certaines diffusions pouvaient rester bloquées au statut en attente de personnalisation même si les messages correspondants avaient été correctement envoyés. (NEO-94471)
* Correction d’un problème où un mécanisme de verrouillage interne pouvait entrer dans une boucle de nouvelle tentative et entraîner une utilisation élevée du processeur sur le serveur. (NEO-94845)
* Correction d’un problème où les mises à jour du modèle de données pouvaient échouer par intermittence. (NEO-84347, NEO-84824)
* Correction d’un problème en raison duquel une erreur « Échec de la vérification des spams » pouvait s’afficher incorrectement lors de la création ou de la modification d’une diffusion. (NEO-53888)
* Correction d’un problème où les personnes destinataires n’étaient pas mises en quarantaine comme prévu après des rebonds temporaires récurrents. (NEO-94422)

## Version 7.4.4 {#release-7-4-4}

### Build 9404 {#build-9404}

[!BADGE Disponibilité générale]{type=Positive url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=fr#rn-statuses" tooltip="Disponibilité générale"}

_18 Novembre 2026_

#### Améliorations de la sécurité {#security-7-4-4-9404}

Adobe a publié des mises à jour de sécurité pour Adobe Campaign Classic qui traitent des vulnérabilités critiques. Nous encourageons les clientes et clients disposant de déploiements on-premise et hybrides à installer les mises à jour dès que possible. Les instances hébergées par Adobe ont déjà été corrigées et ne nécessitent aucune action de la part du client ou de la cliente.

Un redémarrage du serveur Adobe Campaign (nlserver) est nécessaire pour charger le build et terminer le déploiement. Le correctif est actif par défaut après le redémarrage.

### Build 9403 {#build-9403}

[!BADGE Obsolète]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=fr#rn-statuses" tooltip="Obsolète"}

_15 octobre 2026_

#### Améliorations de la sécurité {#security-7-4-4-9403}

Adobe a publié des mises à jour de sécurité pour Adobe Campaign Classic qui traitent des vulnérabilités critiques. Nous encourageons les clientes et clients disposant de déploiements on-premise et hybrides à installer les mises à jour dès que possible. Les instances hébergées par Adobe ont déjà été corrigées et ne nécessitent aucune action de la part du client ou de la cliente. Vous trouverez plus d’informations dans le [bulletin de sécurité](https://www.adobe.com/trust/security/products/campaign/apsb26-162.html){target="_blank"}.

Un redémarrage du serveur Adobe Campaign (nlserver) est nécessaire pour charger le build et terminer le déploiement. Le correctif est actif par défaut après le redémarrage.


### Build 9402 {#build-9402}

[!BADGE Obsolète]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=fr#rn-statuses" tooltip="Obsolète"}

_11 septembre 2026_

#### Améliorations de la sécurité {#security-7-4-4-9402}

Adobe a publié des mises à jour de sécurité pour Adobe Campaign Classic qui traitent des vulnérabilités critiques. Nous encourageons les clientes et clients disposant de déploiements on-premise et hybrides à installer les mises à jour dès que possible. Les instances hébergées par Adobe ont déjà été corrigées et ne nécessitent aucune action de la part du client ou de la cliente. Vous trouverez plus d’informations dans le [bulletin de sécurité](https://helpx.adobe.com/fr/security/products/campaign/apsb26-142.html){target="_blank"}.

Un redémarrage du serveur Adobe Campaign (nlserver) est nécessaire pour charger le build et terminer le déploiement. Le correctif est actif par défaut après le redémarrage.

### Build 9401 {#build-9401}

[!BADGE Obsolète]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=fr#rn-statuses" tooltip="Obsolète"}

_25 août 2026_

#### Améliorations de la sécurité {#security-7-4-4-9401}

Adobe a publié des mises à jour de sécurité pour Adobe Campaign Classic qui traitent des vulnérabilités critiques. Nous encourageons les clientes et clients disposant de déploiements on-premise et hybrides à installer les mises à jour dès que possible. Les instances hébergées par Adobe ont déjà été corrigées et ne nécessitent aucune action de la part du client ou de la cliente. Vous trouverez plus d’informations dans le [bulletin de sécurité](https://helpx.adobe.com/fr/security/products/campaign/apsb26-134.html){target="_blank"}.

Un redémarrage du serveur Adobe Campaign (nlserver) est nécessaire pour charger le build et terminer le déploiement. Le correctif est actif par défaut après le redémarrage.

#### Mise à jour de la liste des URL externes autorisées {#security-enhancement-url-validation-9401}

Cette version comprend une mise à jour de la liste des URL externes autorisées, utilisée pour la diffusion de contenu et les pièces jointes. Assurez-vous que tous les domaines que vous référencez actuellement sont ajoutés à la liste autorisée approuvée de votre instance.

En tant qu’administrateur ou administratrice de Campaign, utilisez le panneau de contrôle pour ajouter à la liste autorisée les URL externes actuellement utilisées dans vos diffusions et suivez le même processus pour toute nouvelle URL externe à l’avenir. Terminez cette activité d’ici le 5 septembre 2026 afin d’éviter tout impact sur les diffusions concernées. Pour connaître la procédure, consultez [Ajouter des autorisations d’URL](https://experienceleague.adobe.com/fr/docs/control-panel/using/instances-settings/url-permissions){target="_blank"}.

### Build 9400 {#build-9400}

[!BADGE Obsolète]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=fr#rn-statuses" tooltip="Obsolète"}

_11 août 2026_

Cette version comprend plusieurs améliorations du produit, des correctifs de sécurité et la mise à niveau vers l’API Adobe Analytics 2.0 pour le connecteur Adobe Analytics.

#### Améliorations de la sécurité {#security-7-4-4-9400}

Adobe a publié des mises à jour de sécurité pour Adobe Campaign Classic qui traitent des vulnérabilités critiques. Nous encourageons les clientes et clients disposant de déploiements on-premise et hybrides à installer les mises à jour dès que possible. Les instances hébergées par Adobe ont déjà été corrigées et ne nécessitent aucune action de la part du client ou de la cliente. Vous trouverez plus d’informations dans le [bulletin de sécurité](https://helpx.adobe.com/fr/security/products/campaign/apsb26-123.html){target="_blank"}.

Un redémarrage du serveur Adobe Campaign (nlserver) est nécessaire pour charger le build et terminer le déploiement. Le correctif est actif par défaut après le redémarrage.

#### Mise à niveau Adobe Analytics 2.0 {#analytics-2-0-7-4-4}

Les API d’Adobe Analytics 1.4 arrivent en fin de vie. Si vous utilisez le connecteur Adobe Analytics, vous devez effectuer la mise à niveau vers ce build et effectuer quelques étapes de migration en fonction de votre déploiement et de votre cas d’utilisation. [Découvrez comment migrer vers l’API Adobe Analytics 2.0](../../technotes/using/analytics-2-migration.md).

## Version 7.4.3 {#release-7-4-3}

### Build 9399 {#build-9399}

[!BADGE Obsolète]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=fr#rn-statuses" tooltip="Obsolète"}

_3 août 2026_

#### Améliorations de la sécurité {#security-7-4-3-9399}

Adobe a publié des mises à jour de sécurité pour Adobe Campaign Classic qui traitent des vulnérabilités critiques. Nous encourageons les clientes et clients disposant de déploiements on-premise et hybrides à installer les mises à jour dès que possible. Les instances hébergées par Adobe ont déjà été corrigées et ne nécessitent aucune action de la part du client ou de la cliente. Vous trouverez plus d’informations dans le [bulletin de sécurité](https://helpx.adobe.com/fr/security/products/campaign/apsb26-120.html){target="_blank"}.

Un [redémarrage du serveur Adobe Campaign (nlserver)](../../production/using/usual-commands.md#restart-services) est nécessaire pour charger le build et terminer le déploiement. Le correctif est actif par défaut après le redémarrage.

### Build 9398 {#build-9398}

[!BADGE Obsolète]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=fr#rn-statuses" tooltip="Obsolète"}

_29 juillet 2026_

#### Améliorations de la sécurité {#security-7-4-3-9398}

Adobe a publié des mises à jour de sécurité pour Adobe Campaign Classic qui traitent des vulnérabilités critiques. Nous encourageons les clientes et clients disposant de déploiements on-premise et hybrides à installer les mises à jour dès que possible. Les instances hébergées par Adobe ont déjà été corrigées et ne nécessitent aucune action de la part du client ou de la cliente. Vous trouverez plus d’informations dans le [bulletin de sécurité](https://helpx.adobe.com/fr/security/products/campaign/apsb26-114.html){target="_blank"}.

Un [redémarrage du serveur Adobe Campaign (nlserver)](../../production/using/usual-commands.md#restart-services) est nécessaire pour charger le build et terminer le déploiement. Le correctif est actif par défaut après le redémarrage.

### Build 9397 {#build-9397}

[!BADGE Obsolète]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=fr#rn-statuses" tooltip="Obsolète"}

_30 juin 2026_

#### Améliorations de la sécurité {#security-7-4-3-9397}

Ce build comprend des correctifs de sécurité et remplace les builds précédents de Campaign Classic v7. Ce build est désormais obsolète pour les déploiements on-premise et hybrides. Nous encourageons les clientes et clients utilisant ces modes de déploiement à installer les mises à jour dès que possible en effectuant une mise à niveau vers le [build 9398](#build-9398) ou un build ultérieur.

#### Autres changements {#changes-7-4-3-9397}

Par défaut, webForm.jsp ignore désormais les paramètres `ctx` fournis par le client ou la cliente. Cela est contrôlé par le paramètre `disableCtxInWebForm` qui est défini sur « vrai » par défaut.

Si vos requêtes webForm transmettent actuellement un paramètre `ctx`, vous pouvez temporairement réactiver ce comportement en ajoutant ce qui suit à <web> l’élément de votre fichier<instance>config-.xml. Prévoyez de mettre fin progressivement à cette utilisation.

```
<web>
  ...
  <jsp disableCtxInWebForm="false" />
  ...
</web>
```

### Build 9396 {#build-9396}

[!BADGE Obsolète]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=fr#rn-statuses" tooltip="Obsolète"}

_9 juin 2026_

Ce build comprend des correctifs de sécurité.

### Build 9394 {#build-9394}

[!BADGE Obsolète]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=fr#rn-statuses" tooltip="Obsolète"}

>[!CAUTION]
>
> La mise à niveau de la console cliente est obligatoire.

_31 mars 2026_

#### Améliorations de la sécurité {#security-7-4-3}

* Pour maintenir une sécurité, une stabilité et une conformité optimales, Debian a été mis à niveau vers la version 13 et PostgreSQL vers la version 17. Reportez-vous à la [matrice de compatibilité](compatibility-matrix.md).

#### Correctifs {#fixes-7-4-3}

>[!NOTE]
>
> Les correctifs répertoriés ci-dessous ont été progressivement déployés sur plusieurs builds 7.4.3 successifs. Accédez au [menu](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version) **[!UICONTROL Aide > À propos…]** pour vérifier que vous disposez du dernier build 9394@28aaec9. Pour plus d’informations, contactez votre représentant ou représentante Adobe.

* Correction d’un problème en raison duquel le composant de code à barres autorisait un paramètre de hauteur illimité, ce qui pouvait entraîner une vulnérabilité de sécurité. (NEO-89984)
* Correction d’un problème où les champs d’énumération dans les listes créées via les workflows ne comportaient pas d’attributs de nom temporaires, ce qui entraînait l’affichage de libellés d’énumération incorrects ou vides dans l’interface. (NEO-91158)
* Correction d’un problème en raison duquel la préparation de la diffusion échouait avec des erreurs de personnalisation lors de l’utilisation des champs targetData dans les workflows avec des activités de déduplication. (NEO-87693)
* Correction d’un problème en raison duquel la concaténation de champs de chaîne à un seul caractère avec d’autres chaînes échouait dans PostgreSQL 15 en raison d’exigences de conversion de type. (NEO-88028)
* Correction d’un problème où les logs de tracking des campagnes collaboratives dans le marketing distribué n’étaient pas écrits dans la base de données en raison d’une incohérence entre les identifiants de diffusion parents et enfants. (NEO-86836)
* Correction d’un problème en raison duquel les logs de diffusion affichaient les messages comme annulés même s’ils étaient correctement envoyés, ce qui affectait particulièrement les diffusions avec planification par vagues. (NEO-78933)
* Correction d’un problème en raison duquel le workflow de nettoyage de la base ne purgeait pas efficacement les données, ce qui pouvait avoir un impact sur les performances. (NEO-76439)

<!-- BUILD 7.0.9394.28aaec9 -->

* Correction d’un problème en raison duquel les statistiques de diffusion n’étaient pas entièrement recalculées pour certaines diffusions, ce qui affectait particulièrement les indicateurs de succès. (NEO-88106) <!-- moved from original 7.4.3 GA Fixes section -->
* Correction d’un problème où la console cliente pouvait se bloquer à l’ouverture de certains workflows référençant un schéma de ciblage en amont manquant. (NEO-28727)
* Correction d’un problème où la version de la console cliente ne pouvait pas être identifiée après un échec de démarrage, car le fichier de version était absent du package d’installation. (NEO-94798)

<!--
other fixes - ommitted from release notes

Internal/non-customer-facing:

* Fixed an internal DevOps build race condition when copying the `teradata_timezones.txt` file during build packaging. (NEO-66532) — internal only; the Jira description states "No impact for customers: either it builds (99.9% of the time) or it does not."
* Fixed an internal CI/CD issue where AWS CodeBuild jobs could fail randomly on EC2 Docker containers when copying files during build. (NEO-90823) — internal CI/CD infrastructure only

Customer-specific hotfixes:

* Fixed an issue where coupon assignment could fail during delivery message preparation due to a SQL syntax error when looking up coupon codes. (NEO-92857) — Verizon only
* Fixed an issue where the error count and status in the `nms:address` table were not consistently updated on the marketing server after recurring soft bounces, causing recipients to not be quarantined as expected even though they were correctly flagged on the mid-sourcing server. (NEO-94422) — Walgreens only
-->

