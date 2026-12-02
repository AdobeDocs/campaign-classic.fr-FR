---
product: campaign
title: Gérer les abonnements
description: Découvrez comment gérer les abonnements dans Adobe Campaign
badge-v8: label="Also applies to v8" type="Positive" tooltip="Also applies to Campaign v8"
feature: Subscriptions
role: User
exl-id: 16dddd4a-2e1a-4c78-8168-f656657bb9b8
TQID: 'https://experienceleague.adobe.com/BrXFZAa9EiCWFYN6DabgLk9pjw3rS5TXCgzV63e5xmE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: e95a583b-fcfa-4524-8666-46a29c828119
    internal-label: Email messaging
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: f4da0e76-df77-451e-ad61-21afb7bd8810
    internal-label: Manage deliverability
  - id: d4adbfcb-4ec0-5691-b003-d940294aa34c
    internal-label: Subscriptions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '1259'
ht-degree: 99%
---
# Gestion des abonnements{#managing-subscriptions}

## À propos des services d&#39;informations {#about-information-services}

Un service d&#39;information est caractérisé par :

* une inscription, un abonnement (opt-in),
* une désinscription, un désabonnement volontaire (opt-out) ou automatique (service à durée limitée : par exemple pour une offre d&#39;essai),
* des mécanismes de confirmation d&#39;inscription et/ou de désinscription (mécanismes simples avec confirmation, double opt-in, etc.),
* un tracking de l’historique des abonnés.

Ces services sont accompagnés, en standard, des rapports et de statistiques spécifiques : tracking des abonnés, niveaux de fidélité, courbes de désinscription, etc.

Pour les emails, les liens de désinscription obligatoires sont automatiquement générés et l&#39;ensemble du processus opt-in/opt-out est alors totalement automatisé avec un tracking des historiques garantissant une totale conformité avec les règlementations en vigueur.

Les opérations d&#39;abonnement/désabonnement aux services peuvent être réalisées selon trois modes différents :

1. manuellement,
1. par un import (abonnement seulement),
1. via un formulaire web,

>[!NOTE]
>
>Un exemple de création d’un formulaire d’abonnement avec double opt-in est présenté dans [cette section](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/content/web-forms/use-cases-web-forms#create-a-subscription--form-with-double-opt-in){target="_blank"} (documentation de Campaign v8).

## Créer un service d&#39;information {#creating-an-information-service}

Vous pouvez créer et gérer des abonnements à des services d&#39;information auxquels seront associés des messages de confirmation ou des diffusions automatiques vers les abonnés.

Pour accéder à la vue d’ensemble des services d’information, ouvrez l’onglet **[!UICONTROL Profils et cibles]** et cliquez sur le lien **[!UICONTROL Services et abonnements]**.

![](assets/s_ncs_user_services_new.png)

Pour éditer un service existant, cliquez sur son nom. Pour créer un service, cliquez sur le bouton **[!UICONTROL Créer]** situé au-dessus de la liste.

![](assets/s_ncs_user_services_add.png)

* Saisissez le nom du service dans le champ **[!UICONTROL Libellé]** et sélectionnez le canal de diffusion : e-mail, mobile, Facebook, X (anciennement Twitter) ou applications mobiles.

  >[!NOTE]
  >
  >Les abonnements Facebook et X sont détaillés dans [cette section](../../social/using/about-social-marketing.md). Les abonnements aux applications mobiles sont détaillés dans [À propos de Mobile App Channel](about-mobile-app-channel.md).

* Pour un service de type E-mail, sélectionnez le **mode de diffusion**. Les modes possibles sont : **[!UICONTROL Newsletter]** ou **[!UICONTROL Viral]**.
* Vous pouvez envoyer des **messages de confirmation** pour une inscription ou une désinscription. Pour ce faire, choisissez les modèles de diffusion à utiliser pour créer les diffusions correspondantes dans les champs **[!UICONTROL Inscription]** et **[!UICONTROL Désinscription]**. Ces modèles doivent être configurés avec un mapping de ciblage de type **[!UICONTROL Inscription]**, sans aucune cible définie. Pour plus d&#39;informations, consultez la section [À propos du canal Email](about-email-channel.md).
* Par défaut, les abonnements sont illimités. Vous pouvez décocher l&#39;option **[!UICONTROL Illimité]** pour définir la durée de validité du service. La durée peut alors être spécifiée en jours (**[!UICONTROL j]**) ou en mois (**[!UICONTROL m]** ).

Une fois le service enregistré, il est ajouté dans la liste Services et abonnements : cliquez sur son nom pour le modifier. Plusieurs onglets sont disponibles. L&#39;onglet **[!UICONTROL Abonnements]** permet de consulter la liste des personnes abonnées au service d&#39;information (onglet **[!UICONTROL Abonnements actifs]**) ou l’historique des inscriptions/désinscriptions (onglet **[!UICONTROL Historique]**). Vous pouvez également ajouter et supprimer des abonnés à partir de cet onglet. Voir [Ajouter et supprimer des abonnés](#adding-and-deleting-subscribers).

![](assets/s_ncs_user_services_subscriptions.png)

Le bouton **[!UICONTROL Détail...]** permet de consulter les propriétés de l&#39;abonnement pour le destinataire sélectionné.

Vous pouvez modifier les propriétés de l&#39;abonnement pour un destinataire.

![](assets/s_ncs_user_services_modify.png)

Depuis le tableau de bord, cliquez sur **[!UICONTROL Rapports]** pour suivre les abonnements : évolution des abonnements, nombre total d’abonnés, etc. Vous pouvez archiver les rapports et consulter les historiques depuis cet onglet.

## Ajouter et supprimer des abonnés {#adding-and-deleting-subscribers}

Depuis l&#39;onglet **[!UICONTROL Abonnements]** d&#39;un service d&#39;information, cliquez sur le bouton **[!UICONTROL Ajouter]** pour abonner des destinataires. Vous pouvez également cliquer avec le bouton droit de la souris dans la liste des abonnés et choisir **[!UICONTROL Ajouter]**. Sélectionnez ensuite le dossier où sont stockés les profils à abonner puis sélectionnez les profils à inscrire et cliquez sur **[!UICONTROL OK]** pour valider.

Pour supprimer des abonnés, sélectionnez-les puis cliquez sur le bouton **[!UICONTROL Supprimer]**. Vous pouvez également cliquer avec le bouton droit de la souris dans la liste des abonnés et choisir **[!UICONTROL Supprimer]**.

Dans les deux cas, vous pouvez envoyer un message de confirmation aux utilisateurs concernés si un modèle de diffusion de désinscription a été joint au service (voir [Créer un service d’information](#creating-an-information-service)). Un avertissement vous permet de valider ou non cette diffusion :

![](assets/s_ncs_user_services_update.png)

Voir [Inscription et désinscription](#subscription-and-unsubscription-mechanisms).

## Diffuser aux abonnés d&#39;un service {#delivering-to-the-subscribers-of-a-service}

Pour diffuser aux abonnés d&#39;un service d&#39;information, vous devez cibler sur les abonnés au service d&#39;information visé, comme dans l&#39;exemple ci-dessous :

![](assets/s_ncs_user_wizard_target_is_a_service01.png)

>[!CAUTION]
>
>Le mapping de ciblage doit être **[!UICONTROL Abonnements]**.

Sélectionnez **[!UICONTROL Abonnés d&#39;un service d&#39;information]** et cliquez sur **[!UICONTROL Suivant]**.

![](assets/s_ncs_user_wizard_target_is_a_service02.png)

Choisissez le service d&#39;information ciblé et cliquez sur **[!UICONTROL Terminer]**.

![](assets/s_ncs_user_wizard_target_is_a_service03.png)

L&#39;onglet **[!UICONTROL Aperçu]** permet de visualiser la liste des abonnés au service d&#39;informations sélectionné.

## Inscription et désinscription {#subscription-and-unsubscription-mechanisms}

Vous pouvez mettre en place des mécanismes d&#39;inscription et de désinscription afin d&#39;automatiser les processus et la gestion des abonnés.

>[!NOTE]
>
>Vous pouvez envoyer un message de confirmation aux nouveaux abonnés.\
>Le contenu de ce message est défini dans le paramétrage du service d&#39;information, depuis le champ **[!UICONTROL Inscription]** ou **[!UICONTROL Désinscription]**.
>
>Les messages de confirmation sont créés à partir des modèles de diffusion indiqués dans ces champs. Ces modèles doivent utiliser le mapping de ciblage des **[!UICONTROL Abonnements]**.

![](assets/s_ncs_user_subscribe_confirmation.png)

### Inscrire un destinataire à un service {#subscribing-a-recipient-to-a-service}

Pour inscrire des destinataires à un service d&#39;information, vous pouvez :

* Ajouter manuellement ce service : pour cela, depuis l&#39;onglet **[!UICONTROL Abonnements]** de leur profil, cliquez sur le bouton **[!UICONTROL Ajouter]** et sélectionnez le service d&#39;information visé.

* Abonnez automatiquement un ensemble de personnes destinataires à ce service. La liste des personnes destinataires peut provenir d’une opération de filtrage, d’un groupe, d’un dossier, d’un import ou d’une sélection manuelle directe à l’aide de la souris. Pour abonner ces destinataires, sélectionnez les profils et cliquez avec le bouton droit de la souris. Sélectionnez **[!UICONTROL Actions > Abonner la sélection à un service]**, puis sélectionnez le service concerné et lancez l&#39;opération.
* Importez des destinataires et abonnez-les automatiquement à un service d’information. Pour cela, sélectionnez le service concerné dans la dernière étape de l’assistant d’import.

  Pour en savoir plus, consultez [cette section](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} (documentation de Campaign v8).

* Utiliser un formulaire web pour que les destinataires puissent s&#39;abonner à un service.

  Pour en savoir plus, consultez [cette section](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/content/web-applications/about-web-applications){target="_blank"} (documentation de Campaign v8).

* Créer un workflow de ciblage et utiliser une boîte de type **[!UICONTROL Service d&#39;inscription]**.

  ![](assets/s_ncs_user_subscribe_from_wf.png)

  Les workflows et leur utilisation sont présentés dans [cette section](https://experienceleague.adobe.com/fr/docs/campaign/automation/workflows/introduction/about-workflows){target="_blank"} (documentation de Campaign v8).

### Désinscrire un destinataire d&#39;un service {#unsubscribing-a-recipient-from-a-service}

#### Désinscription manuelle {#manual-unsubscribing}

Les diffusions par e-mail doivent contenir un lien de désinscription, conformément à la loi. Les personnes destinataires peuvent cliquer sur ce lien pour mettre à jour leur profil et ainsi être exclues des cibles des prochaines diffusions.

Le lien de désinscription par défaut est inséré via le dernier bouton de la barre d’outils de l’éditeur de contenu fourni dans l’assistant de diffusion (voir [À propos de la personnalisation](about-personalization.md)). Lorsque le destinataire clique sur ce lien, le profil est ajouté à la liste bloquée (opt-out), ce qui signifie que ce destinataire ne sera plus ciblé par aucune action de diffusion.

Les personnes destinataires peuvent toutefois choisir de se désinscrire d’un service sans se désinscrire de tous les services. Pour ce faire, vous pouvez utiliser un formulaire web (voir [cette section](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/content/web-forms/adding-fields-to-a-web-form#subscription-checkboxes){target="_blank"} dans la documentation de Campaign v8) ou insérer un lien de désinscription personnalisé. Consultez la [documentation de Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/send/personalize/personalization-blocks.html?lang=fr){target="_blank"}.

Vous pouvez également désinscrire manuellement une personne destinataire à partir de son profil. Pour cela, cliquez sur l&#39;onglet **[!UICONTROL Abonnements]** du destinataire visé, sélectionnez le ou les services d&#39;information concernés et cliquez sur **[!UICONTROL Supprimer]**.

Vous pouvez enfin désinscrire un ou plusieurs destinataires depuis le service d&#39;information concerné. Pour cela, cliquez sur l&#39;onglet **[!UICONTROL Abonnements]** du service, sélectionnez le ou les destinataires concernés et cliquez sur **[!UICONTROL Supprimer]**.

#### Désabonnement automatique {#automatic-unsubscription}

Un service d’information peut avoir une durée limitée. Les personnes destinataires seront automatiquement désabonnées à l’expiration de la période de validité. Cette période est spécifiée dans l&#39;onglet **[!UICONTROL Edition]** des propriétés du service. Elle est exprimée en jours.

![](assets/s_ncs_user_services_delay.png)

Vous pouvez également mettre en place un workflow de désinscription sur une population. Pour cela, vous devez procéder comme pour un workflow d&#39;inscription, mais en sélectionnant l&#39;option **[!UICONTROL Désinscription]**. Voir [Inscrire un destinataire à un service](#subscribing-a-recipient-to-a-service).

### Tracking des abonnés {#subscriber-tracking}

Le lien **[!UICONTROL Rapport]** du tableau de bord permet de suivre les variations d&#39;inscription aux services d&#39;information.

![](assets/s_ncs_user_services_report.png)
