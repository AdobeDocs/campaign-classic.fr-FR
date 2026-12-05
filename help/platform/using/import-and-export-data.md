---
product: campaign
title: Importer et exporter des données
description: Recherchez les pages de Campaign v8 qui décrivent les imports et les exports, ainsi que les informations spécifiques aux déploiements on-premise et hybrides
feature: Monitoring
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 2cbf3f2b-515c-4aef-80c7-b26a76d7f434
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '688'
ht-degree: 12%
---

# Importer et exporter des données {#import-and-export-data}

Campaign vous permet de charger des données issues de fichiers dans la base de données et d’en extraire des données. Vous pouvez exécuter des tâches ponctuelles avec les assistants d’importation et d’exportation ou les automatiser dans des workflows.

>[!NOTE]
>
>Dans le cadre de la transition de Campaign v7 vers v8, la documentation de Campaign Classic a été rationalisé et réorganisé. Les fonctionnalités communes sont désormais disponibles exclusivement dans le jeu de documentation de Campaign v8. Cette page répertorie ces pages et décrit les informations spécifiques aux déploiements on-premise et hybrides.
>
>[![image](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"}

## Import et export dans la documentation de Campaign v8 {#v8-documentation}

* [Importer et exporter des données](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"} (documentation de Campaign v8) : aperçu de toutes les pages d’import et d’export.
* [Utiliser les assistants d&#39;import et d&#39;export](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} (documentation de Campaign v8) : configurer un import ou un export étape par étape, mapper les champs, réconcilier les données et gérer les erreurs.
* [Importer des exemples](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/data/import-export/import-operations-samples){target="_blank"} (documentation de Campaign v8) : exemples génériques pour importer une liste de destinataires, ajouter de nouveaux enregistrements, mettre à jour, insérer et enrichir les données.
* [Surveiller l&#39;exécution des traitements](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/data/import-export/monitoring-jobs-execution){target="_blank"} (documentation de Campaign v8) : suivez les traitements d&#39;import et d&#39;export, lisez leurs logs et rejets et comprenez leur statut.
* [Compresser et chiffrer des fichiers](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} (documentation de Campaign v8) : compressez et chiffrez les fichiers que vous exportez, puis décompressez et déchiffrez les fichiers que vous importez.
* [Bonnes pratiques relatives au serveur SFTP](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} (documentation de Campaign v8) : utilisez le serveur SFTP en toute sécurité et résolvez les problèmes de connexion.
* [Bonnes pratiques en matière d’import et d’export](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/data/import-export/import-export-best-practices){target="_blank"} (documentation de Campaign v8) : veillez à la cohérence de vos données et évitez les erreurs courantes.

## Spécifiques aux déploiements on-premise et hybrides {#on-premise-hybrid}

### Installation des utilitaires de compression et de chiffrement {#install-utilities}

Si votre installation d’Adobe Campaign est on-premise, installez l’utilitaire que vous souhaitez utiliser (par exemple, GPG ou GZIP) ainsi que les clés nécessaires (clé de chiffrement) sur le serveur d’applications. Suivez ensuite les étapes décrites dans [Compresser et chiffrer les fichiers](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} (documentation de Campaign v8).

### Configuration des commandes de pré-traitement {#preprocessing-commands}

Si vous utilisez un déploiement hybride, vous pouvez configurer les commandes de prétraitement utilisées pour décompresser ou déchiffrer les fichiers directement à partir du fichier de configuration du serveur (serverConf.xml). [Découvrez comment configurer des commandes de prétraitement dans le fichier de configuration du serveur](../../installation/using/the-server-configuration-file.md#preprocesscommand).

### Exigences de Panneau de Contrôle {#control-panel}

Pour gérer les clés GPG ou surveiller le stockage de votre serveur SFTP avec le Panneau de Contrôle , votre instance doit être mise à niveau avec la [dernière build GA](../../rn/using/rn-overview.md). Découvrez comment vérifier votre version dans [cette section](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version).

Pour déchiffrer des fichiers avec une clé générée dans le Panneau de Contrôle, votre instance doit également être hébergée sur AWS. Pour vérifier si votre instance est hébergée sur AWS, suivez les étapes présentées sur [cette page](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=fr){target="_blank"}.

### Résolution de l’erreur « Impossible de résoudre le nom d’hôte » {#resolve-host-name}

Lorsqu’un transfert de fichier échoue avec l’erreur « Impossible de résoudre le nom d’hôte », les journaux de session et les vérifications de place sur la liste autorisée de session sont décrits dans la section [Bonnes pratiques relatives au serveur SFTP](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} (documentation de Campaign v8). En outre, si vous pouvez accéder au serveur Adobe Campaign, vérifiez les points suivants :

1. Vérifiez si le nom du serveur a été ajouté au serveur DNS local.
1. Si oui, exécutez la commande suivante sur le serveur Adobe Campaign pour obtenir l’adresse IP :

   `nslookup <server domain name>`

   Cela confirme que le serveur FTP fonctionne et est accessible à partir du serveur d’applications Adobe Campaign.

1. Exécutez les commandes tracert et telnet du serveur Adobe Campaign vers le serveur SFTP pour vérifier s’il existe des problèmes de connexion.
