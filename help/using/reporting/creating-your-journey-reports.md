---
product: adobe campaign
title: Creación de informes de recorrido
description: Obtenga información sobre cómo crear los informes de recorrido
badge: label="Heredado" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 0d2417e9-5b3f-442d-a00d-8b4df239d952
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
feature_v2:
  - id: 7de3230f-9523-5ba5-8d5c-2313288b27ef
    internal-label: Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '887'
ht-degree: 11%
---
# Creación de informes de recorrido {#concept_rfj_wpt_52b}


>[!CAUTION]
>
>¿**Busca Adobe Journey Optimizer**? Haga clic [aquí](https://experienceleague.adobe.com/es/docs/journey-optimizer/using/ajo-home){target="_blank"} para obtener la documentación de Journey Optimizer.
>
>
>_Esta documentación hace referencia a materiales de Journey Orchestration heredados que han sido reemplazados por Journey Optimizer. Póngase en contacto con su equipo de cuentas si tiene alguna pregunta sobre el acceso a Journey Orchestration o Journey Optimizer._


## Acceso y creación de informes {#accessing-reports}

>[!NOTE]
>
>Después de eliminar un recorrido, todos los informes asociados ya no estarán disponibles.

En esta sección se muestra cómo crear o utilizar informes predeterminados. Combine paneles, componentes y visualizaciones para realizar un mejor seguimiento del éxito de sus recorridos.

Para acceder a los informes de sus recorridos y realizar un seguimiento del éxito de sus envíos:

1. En el menú superior, haga clic en la pestaña **[!UICONTROL Home]**.

1. Seleccione el recorrido sobre el que desea crear el informe.

   Tenga en cuenta que también puede acceder a los informes haciendo clic en **Informe** mientras pasa el ratón por encima de un recorrido en la lista de recorridos.

   ![](../assets/dynamic_report_journey.png)

1. Haga clic en el icono **[!UICONTROL Report]** en la parte superior derecha de la pantalla.

   ![](../assets/dynamic_report_journey_2.png)

1. El informe predeterminado **[!UICONTROL Journey summary]** aparece en pantalla. Para acceder a los informes personalizados, haga clic en el botón **[!UICONTROL Close]**.

   ![](../assets/dynamic_report_journey_12.png)

1. Haga clic en **[!UICONTROL Create new project]** para crear su informe desde cero.

   ![](../assets/dynamic_report_journey_3.png)

1. En la ficha **[!UICONTROL Panels]**, arrastre y suelte tantos paneles o tablas de forma libre como sea necesario. Para obtener más información, consulte esta [sección](#adding-panels).

   ![](../assets/dynamic_report_journey_4.png)

1. A continuación, puede empezar a filtrar los datos arrastrando y soltando dimensiones y métricas de la pestaña **[!UICONTROL Components]** a la tabla de forma libre. Para obtener más información, consulte esta [sección](#adding-components).

   ![](../assets/dynamic_report_journey_5.png)

1. Para tener una vista más clara de los datos, puede agregar visualizaciones desde la pestaña **[!UICONTROL Visualizations]**. Para obtener más información, consulte esta [sección](#adding-visualizations).

## Adición de paneles{#adding-panels}

### Añadir un panel en blanco {#adding-a-blank-panel}

Para iniciar el informe, puede agregar un conjunto de paneles a un informe predeterminado o personalizado. Cada panel contiene diferentes conjuntos de datos y está compuesto por tablas de forma libre y visualizaciones.

Este panel le permite crear los informes que necesite. Puede agregar tantos paneles como desee en los informes para filtrar los datos con diferentes periodos de tiempo.

1. Haga clic en el icono **[!UICONTROL Panels]**. También puede agregar un panel si hace clic en **[!UICONTROL Insert tab]** y selecciona **[!UICONTROL New Blank Panel]**.

   ![](../assets/dynamic_report_panel_1.png)

1. Arrastre y suelte **[!UICONTROL Blank Panel]** en su panel.

   ![](../assets/dynamic_report_panel.png)

Ahora puede agregar una tabla de forma libre al panel para comenzar a segmentar los datos.

### Adición de una tabla de forma libre {#adding-a-freeform-table}

Las tablas improvisadas le permiten crear una tabla para analizar los datos mediante las distintas métricas y dimensiones disponibles en la tabla **[!UICONTROL Component]**.

Es posible cambiar el tamaño de cada tabla y visualización, y estas se pueden mover para personalizar mejor el informe.

1. Haga clic en el icono **[!UICONTROL Panels]**.

   ![](../assets/dynamic_report_panel_1.png)

1. Arrastre y suelte el elemento **[!UICONTROL Freeform]** en su panel.

   También puede agregar una tabla si hace clic en la ficha **[!UICONTROL Insert]** y selecciona **[!UICONTROL New Freeform]** o si hace clic en **[!UICONTROL Add a freeform table]** en un panel vacío.

   ![](../assets/dynamic_report_panel_2.png)

1. Arrastre y suelte elementos de la ficha **[!UICONTROL Components]** en las columnas y filas para generar la tabla.

   ![](../assets/dynamic_report_freeform_3.png)

1. Haga clic en el icono **[!UICONTROL Settings]** para cambiar la forma en que se muestran los datos en las columnas.

   ![](../assets/dynamic_report_freeform_4.png)

   **[!UICONTROL Column settings]** está compuesto por:

   * **[!UICONTROL Number]**: permite mostrar u ocultar números de resumen en la columna.
   * **[!UICONTROL Percent]**: permite mostrar u ocultar porcentajes en la columna.
   * **[!UICONTROL Interpret zero as no value]**: permite mostrar u ocultar cuando el valor es igual a cero.
   * **[!UICONTROL Background]**: permite mostrar u ocultar la barra de progreso horizontal en las celdas.
   * **[!UICONTROL Include retries]**: permite incluir reintentos en el resultado. Esto solo está disponible para **[!UICONTROL Sent]** y **[!UICONTROL Bounces + Errors]**.

1. Seleccione una o varias filas y haga clic en el icono **[!UICONTROL Visualize]**. Se agrega una visualización para reflejar las filas seleccionadas.

   ![](../assets/dynamic_report_freeform_5.png)

Ahora puede añadir tantos componentes como necesite y también añadir visualizaciones para proporcionar representaciones gráficas de los datos.

## Adición de componentes{#adding-components}

Los componentes ayudan a personalizar los informes con diferentes dimensiones, métricas y períodos de tiempo.

1. Haga clic en la ficha **[!UICONTROL Components]** para acceder a la lista de componentes.

   ![](../assets/dynamic_report_components.png)

1. Cada categoría presentada en la ficha **[!UICONTROL Components]** muestra los cinco elementos más utilizados; haga clic en el nombre de una categoría para acceder a su lista completa de componentes.

   La tabla de componentes se divide en tres categorías:

   * **[!UICONTROL Dimensions]**: obtenga detalles del registro de envíos, como el explorador o el dominio del destinatario, o el éxito de una entrega.
   * **[!UICONTROL Metrics]**: obtenga detalles sobre el estado de un mensaje. Por ejemplo, si un mensaje se entregó y el usuario lo abrió.
   * **[!UICONTROL Time]**: establezca un período de tiempo para la tabla.

1. Arrastre y suelte los componentes en un panel para filtrar los datos.

Puede arrastrar y soltar tantos componentes como sea necesario y compararlos entre sí.

## Adición de visualizaciones{#adding-visualizations}

La pestaña **[!UICONTROL Visualizations]** le permite arrastrar y soltar elementos de visualización, como área, anillo y gráfico. Las visualizaciones le proporcionan representaciones gráficas de los datos.

1. En la pestaña **[!UICONTROL Visualizations]**, arrastre y suelte un elemento de visualización en un panel.

   ![](../assets/dynamic_report_visualization_1.png)

1. Después de agregar una visualización al panel, los informes detectarán automáticamente los datos de la tabla de forma libre. Seleccione la configuración de la visualización.
1. Si tiene más de una tabla de forma libre, elija el origen de datos disponible para agregar en el gráfico en la ventana **[!UICONTROL Data Source Settings]**. Esta ventana también está disponible si hace clic en el punto de color situado junto al título de la visualización.

   ![](../assets/dynamic_report_visualization_2.png)

1. Haga clic en el botón de configuración **[!UICONTROL Visualization]** para cambiar directamente el tipo de gráfico o lo que se muestra en él, como:

   * **[!UICONTROL Percentages]**: muestra los valores en forma de porcentaje.
   * **[!UICONTROL Anchor Y Axis at Zero]**: fuerza el eje Y a ser cero incluso si los valores están por encima de cero.
   * **[!UICONTROL Legend visible]**: permite ocultar la leyenda.
   * **[!UICONTROL Normalization]**: fuerza la coincidencia de los valores.
   * **[!UICONTROL Display Dual Axis]**: agrega otro eje al gráfico.
   * **[!UICONTROL Limit Max Items]**: limita el número de gráficos mostrados.
   * **[!UICONTROL Threshold]**: permite establecer un umbral en el gráfico. Aparece como una línea de puntos negra.

   ![](../assets/dynamic_report_visualization_3.png)

Esta visualización le permite tener una vista más clara de los datos en los informes.
