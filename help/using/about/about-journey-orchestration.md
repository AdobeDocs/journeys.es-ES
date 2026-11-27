---
product: adobe campaign
title: Acerca de Journey Orchestration
description: Obtenga más información sobre Journey Orchestration
badge: label="Heredado" type="Informative"
feature: Journeys
role: User
level: Beginner
exl-id: 430bac3a-06da-45a8-af90-1dcd1504d532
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
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '459'
ht-degree: 100%
---
# Acerca de [!DNL Journey Orchestration]{#concept_nd3_mqt_52b}


>[!CAUTION]
>
>¿**Busca Adobe Journey Optimizer**? Haga clic [aquí](https://experienceleague.adobe.com/es/docs/journey-optimizer/using/ajo-home){target="_blank"} para obtener la documentación de Journey Optimizer.
>
>
>_Esta documentación hace referencia a materiales de Journey Orchestration heredados que han sido reemplazados por Journey Optimizer. Póngase en contacto con su equipo de cuentas si tiene alguna pregunta sobre el acceso a Journey Orchestration o Journey Optimizer._


Cree casos de uso de orquestación en tiempo real aprovechando los datos contextuales almacenados en eventos o fuentes de datos.

[!DNL Journey Orchestration] es un servicio de aplicaciones integrado en Adobe Experience Platform.

[!DNL Journey Orchestration] permite la orquestación en tiempo real basada en datos contextuales de eventos, información de Adobe Experience Platform o datos de servicios API de terceros. Puede configurar una acción personalizada si utiliza un sistema de terceros para enviar sus mensajes. Si tiene Adobe Campaign Standard, podrá enviar correos electrónicos, notificaciones push y SMS usando las [capacidades de mensajes transaccionales](https://experienceleague.adobe.com/docs/campaign-standard/using/communication-channels/transactional-messaging/getting-started-with-transactional-msg.html?lang=es) de Adobe Campaign Standard.

En la pestaña de configuración de eventos, un **usuario técnico** configura los eventos que se esperan en los recorridos. Los datos entrantes de los eventos se normalizan siguiendo el Modelo de datos de experiencia de Adobe (XDM). Los eventos provienen de las API de ingesta de streaming para eventos autenticados y no autenticados (como eventos del SDK de Adobe Mobile).

En la pestaña de configuración de la fuente de datos, un **usuario técnico** configura:

* Los diferentes campos expuestos desde Adobe Experience Platform en el diseñador de recorridos con fines de acondicionamiento y personalización.
* Las fuentes de datos personalizadas adicionales que se aprovechan en el diseñador de recorridos. Las fuentes de datos personalizadas son conexiones entre sistemas o servicios de terceros y [!DNL Journey Orchestration] a través de API. Puede conectar un sistema de terceros, como un sistema de lealtad. Los servicios de terceros pueden ser, por ejemplo, una API meteorológica.

Con el diseñador de recorridos, un **usuario empresarial** puede arrastrar y soltar fácilmente un evento de entrada, agregar condiciones y especificar la acción que se va a realizar.

A continuación, cree condiciones basadas en lo siguiente:

* tiempo
* datos procedentes de la carga útil de evento
* información procedente de fuentes de datos: fuente de datos del perfil de cliente en tiempo real o fuentes de datos personalizadas

Puede utilizar la condición de división para enviar a las personas en el recorrido a diferentes direcciones.

Mediante actividades de acción, puede enviar un mensaje a través de un sistema de terceros. Si tiene Adobe Campaign Standard, envíe SMS personalizados en tiempo real, notificaciones push o correos electrónicos.

Como [!DNL Journey Orchestration] es multipaso, puede crear escenarios avanzados. Por ejemplo, después de un primer evento y una primera acción, puede arrastrar otros eventos. A continuación, puede agregar una segunda acción, colocar una actividad de espera para esperar un tiempo, agregar una condición dividida para empujar a las personas a dos rutas diferentes y, a continuación, enviar mensajes diferentes.

>[!NOTE]
>
>Esta documentación se actualiza con frecuencia para reflejar los cambios recientes en el producto. Sin embargo, algunas capturas de pantalla pueden diferir ligeramente de la interfaz del producto.
