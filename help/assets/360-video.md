---
title: Vidéo 360/VR
description: Découvrez comment utiliser les vidéos 360 et de réalité virtuelle (VR) dans Dynamic Media.
contentOwner: Rick Brough
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
topic-tags: dynamic-media
content-type: reference
docset: aem65
feature: 360 VR Video
role: User, Admin
solution: Experience Manager, Experience Manager Assets
exl-id: 17e45464-3de4-40a8-b102-ccc9eaba92a3
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: d4b6216b-4a89-4ff0-8ac0-5a699ba23100
    internal-label: Images and videos
subfeature_v2:
  - id: b1c2c8dc-d13a-43c3-9c5b-efc536a708ca
    internal-label: 360 VR Video
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 5d7cffcc64b1f1d3ada2b96354c575e20b92766c
workflow-type: tm+mt
source-wordcount: '1175'
ht-degree: 63%
---
# Vidéo 360/VR {#vr-video}

Les vidéos 360 enregistrent une vue dans chaque direction au même moment. Elles sont tournées à l’aide d’une caméra omnidirectionnelle ou d’un ensemble de caméras. Lors de la lecture sur un écran plat, l’angle de vue est contrôlé par l’utilisateur ou l’utilisatrice ; la lecture sur les appareils mobiles utilise généralement les commandes gyroscopiques intégrées.

Le mode Scene7 de Dynamic Media inclut une prise en charge native de la diffusion de ressources vidéo 360. Par défaut, aucune configuration supplémentaire n’est nécessaire pour l’affichage ou la lecture. Vous diffusez une vidéo 360 avec des extensions vidéo standard telles que .mp4, .mkv et .mov. Le codec le plus courant est H.264.

Cette section décrit l’utilisation de la visionneuse de vidéos 360/VR afin d’effectuer le rendu d’une vidéo équirectangulaire pour une expérience de visionnage immersive d’une pièce, d’une propriété, d’un emplacement, d’un paysage, d’une procédure médicale, etc.

L’audio spatial n’est actuellement pas pris en charge ; si l’audio est mixé en stéréo, la balance (G/D) ne change pas lorsque l’utilisateur modifie l’angle de vue de la caméra.

Voir également [Gestion des paramètres prédéfinis de visionneuse](/help/assets/managing-viewer-presets.md).

## Présentation vidéo 360 {#video-in-action}

Sélectionnez [Station spatiale 360](https://s7d1.scene7.com/s7viewers/html5/Video360Viewer.html?asset=Viewers/space_station_360-AVS) pour ouvrir une fenêtre de navigateur et visionner une vidéo à 360 degrés. Pour modifier l’angle d’affichage pendant la lecture vidéo, faites glisser le pointeur de la souris vers un nouvel emplacement.

![Un échantillon d’une vidéo 360 avec la Station spatiale internationale flottant dans l’espace et la terre et le soleil derrière elle.](assets/6_5_360videoiss_simplified.png)
*Image vidéo de la Station spatiale 360*

## Vidéo 360/VR et Adobe Premiere Pro {#vr-video-and-adobe-premiere-pro}

Vous pouvez utiliser Adobe Premiere Pro pour afficher et modifier des métrages 360/VR. Par exemple, vous pouvez ajouter des logos, du texte, des effets ou des transitions.

Voir [Modification de la vidéo 360/VR](https://helpx.adobe.com/fr/premiere/desktop/edit-projects/edit-vr-content/vr-editing-in-premiere.html).

## Chargement de ressources pour une utilisation avec la visionneuse de vidéos 360 {#uploading-assets-for-use-with-the-video-viewer}

Les ressources vidéo 360 chargées dans Adobe Experience Manager sont considérées comme **Multimédia** sur une page de ressource, comme les ressources vidéo normales.

![6_5_360video-selecttopreview](assets/6_5_360video-selecttopreview.png)
*Ressource vidéo 360 chargée et affichée en mode Carte. La ressource est considérée comme multimédia.*

**Chargement de ressources pour une utilisation avec la visionneuse de vidéos 360 :**

1. Créez un dossier dédié à vos ressources vidéo 360°.
1. [Appliquez un profil de vidéo adaptative au dossier](/help/assets/video-profiles.md#applying-a-video-profile-to-folders).

   Le rendu du contenu vidéo 360 nécessite des résolutions de rendu vidéo source et codées plus élevées que le contenu vidéo standard.

   Vous pouvez utiliser le profil de vidéo adaptative standard déjà fourni avec Dynamic Media. Cependant, la qualité de la vidéo 360 est inférieure à celle de la vidéo standard encodée avec les mêmes paramètres et rendue avec une visionneuse de vidéos standard. Par conséquent, si une vidéo 360 de qualité supérieure est requise, procédez comme suit :

   * Idéalement, votre contenu vidéo 360 d’origine doit avoir l’une des résolutions suivantes :

     * 1 080p - 1 920 x 1 080, connu sous le nom de résolution Full HD ou FHD ou
     * 2160p – 3840 x 2160, connu sous le nom de résolution 4K, UHD ou Ultra HD. Cette résolution d’affichage importante est le plus souvent utilisée sur les téléviseurs et moniteurs d’ordinateur Premium. La résolution 2160p est appelée « 4K », car la largeur est d’environ 4 000 pixels. Plus précisément, elle offre quatre fois plus de pixels que la résolution 1080p.

   * [Créez un profil de vidéo adaptative personnalisé](/help/assets/video-profiles.md#creating-a-video-encoding-profile-for-adaptive-streaming) avec des rendus de qualité supérieure. Par exemple, créez un profil de vidéo adaptative qui contient les trois paramètres suivants :

     * Largeur=auto ; hauteur=720 ; bitrate=2500 Kbit/s
     * Largeur=auto ; hauteur=1080 ; bitrate=5000 Kbit/s
     * Largeur=auto ; hauteur=1440 ; bitrate=6600 Kbit/s

   * Traitez le contenu vidéo 360 dans un dossier destiné exclusivement aux ressources vidéo 360.

   Cette approche impose des exigences plus élevées au réseau et aux processeurs des utilisateurs finaux.

1. [Chargez votre vidéo dans le dossier](/help/assets/managing-video-assets.md#upload-and-preview-video-assets).

## Remplacement du rapport d’aspect par défaut des vidéos 360  {#overriding-the-default-aspect-ratio-of-videos}

Pour qu’une ressource téléchargée soit qualifiée de vidéo 360 à utiliser avec la visionneuse de vidéos 360, la ressource doit avoir un rapport d’aspect de 2.

Par défaut, Experience Manager détecte la vidéo comme étant « 360 » si son rapport d’aspect (largeur/hauteur) est de 2.0. Si vous êtes administrateur, vous pouvez remplacer le paramètre de format par défaut de 2 en définissant la propriété facultative `s7video360AR` dans CRXDE Lite comme suit :

* `/conf/global/settings/cloudconfigs/dmscene7/jcr:content`

  * **Type de propriété** - Double
  * **Valeur** - rapport d’aspect, 2.0 par défaut.

Une fois cette propriété définie, elle prend effet immédiatement sur les vidéos qui existent déjà ainsi que sur celles qui viennent d’être chargées.

Le rapport d’aspect s’applique aux ressources vidéo 360 pour la page des détails de la ressource et le [composant de gestion de contenu web média de vidéo 360](/help/assets/adding-dynamic-media-assets-to-pages.md#dynamic-media-components).

Commencez par télécharger les vidéos 360.

## Aperçu d’une vidéo 360 {#previewing-video}

Vous pouvez utiliser la prévisualisation pour voir à quoi ressemble votre vidéo 360 pour les clients. Cela permet de s’assurer qu’il se comporte comme prévu.

Consultez également [Modification des paramètres prédéfinis de visionneuse](/help/assets/managing-viewer-presets.md#editing-viewer-presets).

Lorsque vous êtes satisfait de la vidéo 360, vous pouvez la publier.

Consultez [Incorporation de la visionneuse de vidéos ou d’images dans une page web](/help/assets/embed-code.md).
Consultez [Liaison d’URL à une application web](/help/assets/linking-urls-to-yourwebapplication.md). La méthode de liaison basée sur une URL n’est pas possible si votre contenu interactif contient des liens avec des URL relatives, telles que des liens vers des pages Experience Manager Sites.
Voir [Ajout de ressources Dynamic Media aux pages](/help/assets/adding-dynamic-media-assets-to-pages.md).

**Pour prévisualiser une vidéo 360 :**

1. Dans **[!UICONTROL Assets]**, accédez à une vidéo 360 que vous avez créée. Sélectionnez la ressource vidéo 360 afin de pouvoir l’ouvrir en mode aperçu.

   ![6_5_360video-selecttopreview-1](assets/6_5_360video-selecttopreview-1.png)

   Sélectionnez la ressource vidéo 360 afin de pouvoir prévisualiser la vidéo.

1. Dans la page d’aperçu, dans le coin supérieur gauche de la page, sélectionnez le menu déroulant puis sélectionnez **[!UICONTROL Visionneuses]**.

   ![6_5_360video-preview-viewers](assets/6_5_360video-preview-viewers.png)

   Dans la liste des visionneuses, sélectionnez **[!UICONTROL Video360_social]**, puis effectuez l’une des opérations suivantes :

   * Faites glisser le pointeur de la souris sur la vidéo si vous souhaitez modifier l’angle de vue de la scène statique.
   * Sélectionnez le bouton **[!UICONTROL Lecture]** de la vidéo si vous souhaitez commencer la lecture. Pour modifier l’angle d’affichage pendant la lecture de la vidéo, faites glisser le pointeur de la souris sur la vidéo.

   ![Capture d’écran de la Station spatiale internationale flottant dans l’espace avec la terre et le soleil en arrière-plan.](assets/6_5_360video-preview-video360-social.png)*Capture d’écran de vidéo 360.*

   * Dans la liste des visionneuses, sélectionnez **[!UICONTROL Video360VR]**.

     La vidéo de réalité virtuelle (VR) est un contenu vidéo immersif auquel les utilisateurs accèdent à l’aide d’un casque de réalité virtuelle. À l’instar des vidéos ordinaires, vous créez une vidéo de réalité virtuelle au début, lorsqu’elle est en cours d’enregistrement ou capturée à l’aide de caméras à 360 degrés.

   ![Capture d&#39;écran d&#39;un gros plan de la Station spatiale internationale flottant dans l&#39;espace avec la terre et le soleil partiellement visibles en arrière-plan](assets/6_5_360video-preview-video360vr.png)
   *Capture d’écran d’une vidéo 360 VR.*

1. Dans le coin supérieur droit de la page, sélectionnez **[!UICONTROL Fermer]**.

## Publication d’une vidéo 360 {#publishing-video}

Publiez la vidéo 360 pour pouvoir l’utiliser. La publication d’une vidéo 360 active l’URL et le code intégré. Elle publie également la vidéo 360 sur le cloud Dynamic Media intégré au CDN pour un débit évolutif et performant.

Voir [Publication de Dynamic Media Assets](/help/assets/publishing-dynamicmedia-assets.md) pour plus d’informations sur la publication de vidéos 360.
Consultez également la section [Incorporation de la visionneuse de vidéos ou d’images dans une page web](/help/assets/embed-code.md).
Voir aussi [Liaison d’URL à une application web](/help/assets/linking-urls-to-yourwebapplication.md). La méthode de liaison basée sur une URL n’est pas possible si votre contenu interactif contient des liens avec des URL relatives, telles que des liens vers des pages Experience Manager Sites.
Voir aussi [Ajouter Dynamic Media Assets aux pages](/help/assets/adding-dynamic-media-assets-to-pages.md).
