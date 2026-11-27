---
product: adobe campaign
title: Aprovechamiento de puntuaciones de fatiga
description: Aprenda a aprovechar las puntuaciones de fatiga en recorrido
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
badge: label="Heredado" type="Informative"
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '263'
ht-degree: 7%
---

# Aprovechamiento de la IA de Recorrido {#concept_dsh_1ry_wfb}

Este caso de uso le mostrará cómo aprovechar las puntuaciones de fatiga para evitar solicitar en exceso a sus clientes en sus recorridos.

>[!NOTE]
>
>La capacidad de puntuación de fatiga predictiva solo está disponible para los clientes que usan [Adobe Experience Platform Data Connector](https://experienceleague.adobe.com/docs/campaign-standard/using/integrating-with-adobe-cloud/adobe-experience-platform/data-connector/aep-about-data-connector.html?lang=es).

## Configuración del evento {#section_ptb_ws1_ffb}

Siga los pasos descritos en [esta página](../event/about-events.md).

## Configuración de la fuente de datos {#section_o3n_4yy_wfb}

Siga estos pasos para seleccionar los campos de puntuación de fatiga en la fuente de datos integrada:

1. En el panel de menú, seleccione **[!UICONTROL Admin]**. En la sección **[!UICONTROL Data sources]**, haga clic en **[!UICONTROL Manage]**.
1. Seleccione la fuente de datos integrada de Adobe Experience Platform.

   ![](../assets/journey23.png)

1. Compruebe que los campos requeridos para su caso de uso estén seleccionados.
1. Haga clic en **[!UICONTROL Add a New Field Group]**, seleccione el modelo **[!UICONTROL Profiles]** y agregue los campos **[!UICONTROL fatigueLevel]** y **[!UICONTROL fatigueScore]** (en _journeyAI > emailScore > fatiga_).

   ![](../assets/journeyuc3_1.png)

1. Haga clic en **[!UICONTROL Save]**.

## Construcción del recorrido {#section_uzm_pyy_wfb}

Para crear, validar y publicar el recorrido, siga los pasos descritos en [esta página](../building-journeys/journey.md).

En nuestro caso de uso, estamos aprovechando el campo **[!UICONTROL fatigueLevel]**. También puede utilizar el campo **[!UICONTROL fatigueScore]**.

Siga estos pasos para aprovechar el nivel de fatiga en el recorrido:

1. Añada un evento y una condición en el recorrido.

   ![](../assets/journeyuc2_14.png)

1. Elija el tipo **[!UICONTROL Data Source Condition]** y haga clic en el campo **[!UICONTROL Expression]** .

   ![](../assets/journeyuc3_2.png)

1. Con el editor de expresiones simple, busque el campo **[!UICONTROL fatigueLevel]** (_ExperiencePlatformDataSource > JourneyAIScores > Profile > journeyAI > emailScore > fatigue_), suéltelo a la derecha y cree la siguiente condición: &quot;fatigueLevel es igual a &quot;Low&quot;. Haga clic en **[!UICONTROL Ok]**.

   ![](../assets/journeyuc3_3.png)

   La expresión avanzada es:

   ```
   #{ExperiencePlatformDataSource.JourneyAIScores.Profile.journeyAI.emailScore.fatigue.fatigueLevel} == "low"
   ```

1. En la condición, cree otras dos rutas para niveles de fatiga medios y altos.

   ![](../assets/journeyuc3_4.png)

1. Ahora puede agregar diferentes acciones para cada nivel de fatiga.

   ![](../assets/journeyuc3_5.png)
