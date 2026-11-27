---
title: Actualización a Adobe Journey Optimizer
description: Obtenga información sobre la actualización a Adobe Journey Optimizer
hide: true
exl-id: 887fd3bb-bcd3-4a6d-9817-43049c51ecba
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
badge: label="Heredado" type="Informative"
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '773'
ht-degree: 3%
---
# Actualizar el entorno de Journey Orchestration a Adobe Journey Optimizer{#ugrade-ajo}

## ¿Qué es Adobe Journey Optimizer?

Adobe Journey Optimizer es una aplicación ágil y escalable creada de forma nativa en Adobe Experience Platform para organizar y ofrecer recorridos del cliente personalizadas, conectadas y puntuales en cualquier aplicación, dispositivo, pantalla o canal.

## ¿Qué es Journey Orchestration?

Journey Orchestration es un servicio creado en Adobe Experience Platform que le permite adaptar los recorridos individuales de cada cliente en función de su comportamiento y preferencias anteriores. Journey Orchestration es la aplicación precursora de Journey Optimizer.

## ¿Por qué debería pasarme a Adobe Journey Optimizer?

**Acceso a una interfaz optimizada** con funciones de Experience Platform que brinda acceso rápido a recorridos, conjuntos de datos, perfiles, alertas y más. Ya no es necesario realizar interacciones entre Adobe Experience Platform y Journey Orchestration para acceder a esquemas o conjuntos de datos, todo está disponible directamente desde Adobe Journey Optimizer. Para obtener más información, consulte esta [página](https://experienceleague.adobe.com/docs/journey-optimizer/using/get-started/user-interface.html?lang=es).

<table>
<tr>
<th>Antes</th>
<th>Después</th>
</tr>
<tr>
<td><img src="../assets/migration-ajo-1.png"><p>Acceso a las secciones Recorridos, Segmentos y Administración (fuentes de datos, eventos y acciones) en Journey Orchestration. Se puede acceder a los segmentos y conjuntos de datos en Adobe Experience Platform. </p></td>
<td><img src="../assets/migration-ajo-2.png"><p>Acceso a Recorridos, segmentos, administradores, segmentos y conjuntos de datos <strong>todo en Adobe Journey Optimizer</strong>. <strong>También se puede acceder a funciones adicionales de Adobe Experience Platform</strong> aquí.</p></td>
</tr>
</table>

**Nueva interfaz de informes** y acceso a las nuevas características de informes:

<table>
<tr>
<th>Antes</th>
<th>Después</th>
</tr>
<tr>
<td><img src="../assets/migration-ajo-5.png"></td>
<td><img src="../assets/migration-ajo-6.png"><p><strong>Vista global</strong> le permite medir el impacto de sus recorridos y envíos durante un período de tiempo seleccionado. Para obtener más métricas en tiempo real, puedes acceder a <strong>Live view</strong>. Para cada canal de entrega que se use en sus recorridos (correo electrónico, SMS, push), hay disponible una <strong>sección</strong> dedicada en el informe para ver las métricas. Esto solo se aplica si usa <strong>funciones de mensajería de Adobe Journey Optimizer</strong> listas para usar. Póngase en contacto con el equipo de su cuenta para obtener más información.</p></td>
</tr>
</table>

Cualquier evolución para mejorar la experiencia de creación de informes o enriquecerla después de las nuevas versiones de funciones solo está disponible en la nueva interfaz de creación de informes. Empiece a utilizarlo para obtener una experiencia de Adobe Journey Optimizer más completa.

Aproveche otras **funciones de Adobe Journey Optimizer** actuales y las nuevas que salen, como Control de acceso de nivel de campo y Control de acceso de nivel de objeto. Póngase en contacto con el equipo de su cuenta para obtener más información.

## ¿Cómo actualizar mi entorno de Journey Orchestration?

1. Póngase en contacto con el equipo de su cuenta para actualizar el acuerdo con Adobe.
1. Espere a que nuestro equipo de ingeniería complete el cambio.
1. Actualice los permisos utilizando los perfiles de producto de Journey Optimizer. Consulte [esta página](https://experienceleague.adobe.com/docs/journey-optimizer/using/administration/ootb-product-profiles.html?lang=es).
1. Ahora tiene acceso a Adobe Journey Optimizer.

## Preguntas frecuentes

### ¿Debo planificar algo para pasar de Journey Orchestration a Adobe Journey Optimizer?

No, no hay migración, no se necesita trabajo de usted, no hay tiempo de inactividad y no hay inversión adicional. Solo tiene que actualizar el acuerdo con Adobe y nosotros nos encargamos del resto. Póngase en contacto con el representante de su cuenta para obtener instrucciones sobre cómo iniciar este proceso.

### ¿Perderé algo después del cambio?

No, conservará todos los objetos de Journey Orchestration y Adobe Experience Platform existentes: esquemas, conjuntos de datos, recorridos, eventos, fuentes de datos y acciones. No se perderá nada, todos los recorridos en directo seguirán funcionando sin interrupciones.

<table>
<tr>
<th>Antes</th>
<th>Después</th>
</tr>
<tr>
<td><img src="../assets/migration-ajo-7.png"></td>
<td><img src="../assets/migration-ajo-8.png"></td>
</tr>
</table>

### Todavía veo Journey Orchestration en el conmutador de aplicaciones, ¿es normal?

![](../assets/migration-ajo-9.png)

Sí, es normal. Es posible que siga viendo el elemento de Journey Orchestration durante unos días después de la actualización. Utilice la de Journey Optimizer.

### ¿Qué sucede si utilizo Journey Orchestration con Adobe Campaign Standard hoy?

Al pasar a Adobe Journey Optimizer, aún podrá utilizar la integración entre Recorrido y Adobe Campaign Standard diseñando el recorrido del cliente en Adobe Journey Optimizer y permitiendo que Adobe Campaign Standard realice la entrega.

Sin embargo, debido al funcionamiento de la pila de informes de Adobe Journey Optimizer, el sistema de informes no combinará datos de Recorrido y de Campaign Standard. La información de recorrido estará disponible en los informes de Adobe Journey Optimizer y la información de envío en Adobe Campaign Standard. Se puede configurar Experience Platform para que devuelva los datos de Adobe Campaign Standard a Adobe Experience Platform, de modo que estén disponibles para Customer Journey Analytics ([más información](https://business.adobe.com/es/products/experience-platform/customer-journey-analytics.html)) u otras herramientas de informes de terceros, como Tableau o Power BI.

Los informes de Adobe Journey Optimizer funcionan mejor cuando se utilizan las funciones de mensajería integradas de Adobe Journey Optimizer (disponibles en ofertas de Adobe Journey Optimizer dedicadas). Para obtener más información sobre cómo crear mensajes en el lienzo de recorrido, consulte esta [página](https://experienceleague.adobe.com/docs/journey-optimizer/using/messages/messages-in-journeys.html?lang=es).

Póngase en contacto con el equipo de su cuenta para obtener más información.
