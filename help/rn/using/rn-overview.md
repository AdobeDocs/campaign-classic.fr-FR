---
product: campaign
title: Prise en main des mises à niveau
description: En savoir plus sur les mises à niveau de Campaign Classic
feature: Release Notes
role: User
level: Beginner
exl-id: 7a05fdff-8f9d-4e8d-812e-0f1509db5499
TQID: 'https://experienceleague.adobe.com/xs5sqsIqs9u-a9TrKo5EgFIpNTtxhy8y0-YIlDyUxp0'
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 1b8805ac952da110858c88fc2c252aece69ad2bf
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 98%
---
# Mise à jour des versions {#rn-overview}

Adobe Campaign Classic publie régulièrement des mises à jour de produit qui comportent de nouvelles fonctionnalités et de nouveaux correctifs et améliorent les performances, la sécurité et la convivialité. Ces mises à jour sont publiées comme des **builds de produit**. Des informations détaillées sur chaque nouvelle build sont disponibles dans les [notes de mise à jour](latest-release.md).

<!--
## Product versions

For Campaign, the version naming is the following:

1. Campaign Major version are v7 and v8.
1. A Minor version is a sub-version of a Major version. For example: v7.3, v7.4.
1. A Patch version is a post-release fix. For example: v7.3.2, v7.3.3.


Aligned with this naming, Campaign has 3 types of upgrades:

1. Major Upgrades - A major upgrade is an upgrade to a new version of Adobe Campaign (ex: v7 to v8)
1. Minor Upgrades - A minor upgrade brings new features, enhancements and fixes (ex: 7.4.X to 7.5.X)
1. Patch Upgrades - A patch upgrade includes fixes only (ex: 8.5.1 to 8.5.2)
-->

## Statuts des versions {#rn-statuses}

Chaque nouvelle build est fournie avec un statut identifié par une couleur dans les [notes de mise à jour](latest-release.md).

| Statut | Description |
|---|---|
| [!BADGE Disponibilité générale]{type=Positive} | Disponibilité générale : dernière build stable, validée en production et recommandée par Adobe. |
| [!BADGE Disponibilité limitée]{type=Informative} | Déploiement à la demande uniquement. |
| [!BADGE Obsolète]{type=negative} | Aucun déploiement. Aucun correctif. Les implémentations existantes doivent être mises à niveau. |

## Cycle de publication des versions {#rn-cycle}

Adobe Campaign bénéficie de mises à jour régulières. Cette fréquence régulière de mises à jour a pour but de vous fournir les dernières fonctionnalités et améliorations. Vous bénéficiez ainsi d’un environnement sécurisé et d’une expérience optimale avec notre produit.

Pour cette raison, il est essentiel que vous **exécutiez la dernière build stable** d’Adobe Campaign. Vous obtiendrez également un meilleur support, car l’identification, la reproduction et la résolution d’un problème sur une build récente sont généralement beaucoup plus rapides. De plus, de nombreux problèmes que vous pouvez rencontrer ont déjà été corrigés dans les builds les plus récentes.

>[!NOTE]
>
> Chaque build est cumulatif : il comprend l’ensemble des fonctionnalités, améliorations et correctifs fournis dans les versions antérieures de la même version, en plus de ses propres modifications. Vous n’avez pas besoin d’installer chaque build intermédiaire pour bénéficier des correctifs précédents : l’installation du dernier build vous met à jour avec tout ce qui est inclus dans les builds précédents.

En tant qu’utilisateur hébergé, vous bénéficiez automatiquement de la mise à niveau avec la dernière build stable sans que vous n’ayez aucune action à effectuer. En savoir plus dans la section [Mise à niveau annuelle](#yearly-upgrade). Si vous migrez depuis une ancienne build, Adobe vous recommande d’effectuer d’abord la mise à niveau vers cette build.

## Correctifs urgents {#hotflixes}

Dans des cas exceptionnels, Adobe peut fournir un correctif spécifique à la clientèle pour résoudre un problème avant qu’un correctif ne soit disponible dans une version standard. Les demandes de correctif sont évaluées au cas par cas et ne font pas partie du cycle standard de publication de la version.

Les demandes de correctif doivent être envoyées via l’assistance clientèle d’Adobe. Si la demande est approuvée, un correctif est préparé pour la cliente ou le client et la version du produit. Un correctif n’est pas une version générale pour toute la clientèle ; Adobe peut approuver son partage avec d’autres clientes et clients concernés après examen.

Les détails du correctif ne sont pas nécessairement inclus dans les notes de mise à jour publiques lors de la diffusion du correctif. Adobe peut inclure ultérieurement un correctif dans une version standard pour la version applicable. L’inclusion et le calendrier ne sont pas garantis. Consultez les notes de mise à jour pour connaître les modifications incluses dans chaque version standard.

Ce processus de correctif spécifique à la cliente ou au client est distinct de la politique relative aux correctifs de sécurité critiques décrite ci-dessus, en vertu de laquelle Adobe peut appliquer des correctifs de sécurité critiques aux environnements hébergés sans préavis.

### Correctifs de sécurité pour les environnements hébergés {#security-patching}

Pour préserver l’intégrité des environnements hébergés, Adobe se réserve le droit d’appliquer des correctifs de sécurité critiques à tout moment et sans préavis, afin de corriger les vulnérabilités le plus rapidement possible. Ces correctifs sont déployés sans interruption de service. Cette pratique est conforme aux normes de gouvernance de la sécurité d’Adobe, selon lesquelles l’urgence de la correction d’une vulnérabilité critique prévaut sur la notification préalable.

## Recommandations {#rn-recommendations}

Pour garantir une configuration stable, Adobe vous recommande d’installer **la même build** sur tous les serveurs qui s’exécutent sur la même configuration client.

En outre, sauf mention contraire dans les [notes de mise à jour](latest-release.md), la console cliente doit utiliser **la même build** que l’instance de serveur.

Pour garder votre implémentation à jour, veillez à lire les pages [Fonctionnalités obsolètes et supprimées](../../rn/using/deprecated-features.md) et [Matrice de compatibilité](../../rn/using/compatibility-matrix.md) avec chaque nouvelle version.

## Processus de mise à niveau{#process-upgrade}

En tant que cliente et client hébergés, Managed Services ou hybride, contactez l’assistance clientèle Adobe pour que votre environnement soit mis à niveau.

En tant qu’utilisateur et utilisatrice On-Premise, vous pouvez effectuer la mise à niveau. Pour cela, vous devez [télécharger la dernière build stable (GA)](https://experience.adobe.com/#/downloads/content/software-distribution/fr/campaign.html) et mettre à niveau tous vos environnements.

Pour en savoir plus sur le [processus de mise à niveau](../../production/using/build-upgrade.md), consultez la [FAQ sur la mise à niveau des builds](../../platform/using/faq-build-upgrade.md).

## Mise à niveau annuelle {#yearly-upgrade}

Adobe s’engage à vous offrir une expérience optimale et de la valeur ajoutée grâce à ses solutions logicielles. L’entreprise veille à ce que vous ayez accès aux toutes dernières versions des technologies connexes utilisées par nos solutions pour exécuter leurs tâches.

Adobe Campaign Classic, en particulier, utilise toute une gamme de technologies pour offrir une valeur ajoutée. Cette combinaison de technologies requiert que vous effectuiez régulièrement une mise à niveau de votre ou vos instances Campaign Classic afin que les toutes dernières versions soient utilisées pour offrir une sécurité, une stabilité et des performances supérieures.

En tant qu’utilisateur hébergé, vous bénéficiez automatiquement de la mise à niveau avec le dernier build GA sans que vous n’ayez aucune action à effectuer. Pour en savoir plus, consultez les FAQ ci-dessous.

### Pourquoi mon entreprise a-t-elle besoin de cette mise à niveau ?

En tant que cliente et client hébergés, si votre compte a été identifié comme devant mettre à niveau une ou plusieurs des technologies liées à Campaign Classic et mettre à niveau votre infrastructure vers la build (de v7.2.1 à v7.3.3, par exemple) et/ou la version actuelle (de v7 à v8), Adobe vous en informe directement.

En tant que client on-premise ou hybride utilisant une build plus ancienne, Adobe vous invite à passer à la dernière build stable (GA).

Votre compte sera ainsi protégé contre les vulnérabilités et pourra tirer parti des technologies de performances les plus récentes. Cette mise à niveau permettra aussi d’effectuer à l’avenir des mises à niveau plus simples et régulières de votre compte. Celles-ci nécessiteront, en outre, moins de tâches manuelles et d’intervention.

### Quelles sont la procédure et la chronologie de cette mise à niveau ?

L’équipe d’Adobe accompagne et guide votre entreprise tout au long de ce parcours.

Une équipe constituée de représentants et représentantes de l’assistance clientèle, de responsables produit, d’ingénieurs et ingénieures, de spécialistes des opérations techniques et de consultants et consultantes produit est là pour vous accompagner et assurer le bon déroulement de l’expérience.

### Avantages

<tr>
  <td>
      <img alt="Sécurité" src="assets/do-not-localize/security.png"/>
    <div>
    <strong>Amélioration de la sécurité</strong>
    </div>
    <ul>
    <li>Les technologies utilisées par Adobe Campaign Classic offrent une réelle valeur ajoutée.</li>
    <li>Toutes vos instances doivent être mises à jour pour garantir la sécurité.</li>
    <li>La sécurité nécessite une attention constante et une maintenance proactive.</li>
    <li>Les risques liés à la sécurité sont omniprésents et ne peuvent être ignorés : chaque mise à niveau de Campaign Classic améliore la sécurité.</li>
    </ul>
  </td>

<td>
      <img alt="Support" src="assets/do-not-localize/support.png" />
    <div>
    <strong>Amélioration du support</strong>
    </div>
    <ul>
    <li>De fait, la plupart des problèmes sont résolus grâce aux mises à niveau et peuvent être évités.</li>
    <li>Des mises à niveau régulières permettent de relever les défis auxquels les entreprises doivent faire face et augmentent ainsi leur efficacité.</li>
    <li>Le nombre d’interventions de l’assistance clientèle est réduit, ce qui entraîne des résolutions plus rapides. Il est ainsi possible d’accorder davantage d’attention aux problèmes non liés aux mises à niveau</li>
    </ul>
  </td>
</tr>

<tr>
  <td>
      <img alt="Maintenance" src="assets/do-not-localize/maintenance.png"/>
    <div>
    <strong>Amélioration de la maintenance et de la stabilité</strong>
    </div>
    <ul>
    <li>Au fil du temps, l’équipe Adobe Campaign identifie les moyens d’améliorer la stabilité et les performances du produit, ainsi que de résoudre les problèmes connus.</li>
    <li>La mise à niveau met votre instance à jour avec ces améliorations et élimine les défis courants auxquels sont confrontées les entreprises qui connaissent une croissance rapide et/ou des instances Campaign Classic de plus en plus complexes.</li>
    <li>Les équipes marketing et informatiques de votre entreprise bénéficient des améliorations apportées à la pile technologique qui alimente Campaign Classic.</li>
    </ul>
  </td>

<td>
      <img alt="Mise à niveau de build" src="assets/do-not-localize/upgrades.png" />
    <div>
    <strong>Mises à niveau plus faciles</strong>
    </a>
    </div>
    <ul>
    <li>Les efforts que demande une mise à niveau de votre instance Campaign Classic et la complexité de celle-ci augmentent avec l’écart entre deux versions.</li>
    <li>Plus votre entreprise attend, plus la mise à niveau est complexe (et plus vous êtes exposé à des vulnérabilités).</li>
    <li>Des mises à jours régulières réduisent le temps d’arrêt nécessaire pour les effectuer et limitent le risque de régression.</li>
    </ul>
  </td>
</tr>
</table>

## Ressources supplémentaires{#support}

* [Trouver votre version de Campaign](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version)
* [Aide et support](../../campaign-classic-home.md)
* [Versions du panneau de contrôle](https://experienceleague.adobe.com/docs/control-panel/using/release-notes.html?lang=fr)
* [Fonctionnalités obsolètes et supprimées](../../rn/using/deprecated-features.md)
* [FAQ sur la mise à niveau de build](../../platform/using/faq-build-upgrade.md)

Pour être informé des nouvelles versions de la solution [!DNL Adobe CX Enterprise], abonnez-vous à la [Mise à jour prioritaire des produits Adobe](https://www.adobe.com/fr/subscription/priority-product-update.html).
