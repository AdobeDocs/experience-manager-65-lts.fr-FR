---
title: Activation de la protection de lien dynamique dans Dynamic Media
description: Informations sur la manière d’activer la protection de lien dynamique dans Dynamic Media.
contentOwner: Rick Brough
topic-tags: dynamic-media
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
content-type: reference
role: User, Admin
feature: Configuration
solution: Experience Manager, Experience Manager Assets
exl-id: 56eb956e-c6a8-464b-980a-28e0dab0da7c
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: da0dfbce-df02-4f8b-b32d-a4e3b1d05085
    internal-label: Configuration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: d74a0ca06e91959f1df22afe233214d51dd18eb0
workflow-type: tm+mt
source-wordcount: '195'
ht-degree: 46%
---
# Configuration de la protection de lien dynamique dans Dynamic Media {#activating-hotlink-protection-in-dynamic-media}

On parle de lien dynamique lorsqu’un site web tiers utilise le code HTML pour afficher une image de votre site web. La bande passante est consommée chaque fois que l’image est demandée, car le navigateur du visiteur y accède directement depuis votre serveur. La *protection* de lien dynamique est une méthode qui empêche d’autres sites web d’établir un lien direct vers des images ou du contenu CSS ou javascript figurant sur vos pages web. Cette configuration permet de réduire l’utilisation inutile de bande passante sous votre compte Dynamic Media.

L’[assistance clientèle d’Experience Manager](https://experienceleague.adobe.com/fr?support-solution=Experience+Manager&lang=fr#support) peut configurer un filtre référent au niveau du réseau de diffusion de contenu (CDN) afin que le contenu Dynamic Media ne soit diffusé que sur des sites web figurant sur votre liste de sites web autorisés.

>[!NOTE]
>
>Cette fonctionnalité nécessite l’utilisation du réseau CDN standard fourni avec Adobe Experience Manager Dynamic Media. Aucun autre réseau de diffusion de contenu (CDN) personnalisé n’est pris en charge avec cette fonctionnalité. Pour activer la protection de lien dynamique, un administrateur doit envoyer un ticket d’assistance clientèle Adobe pour demander la modification de la configuration de votre compte Dynamic Media. L’activation de la protection de lien dynamique n’entraîne aucun coût supplémentaire.
