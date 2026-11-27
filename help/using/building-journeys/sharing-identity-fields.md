---
product: adobe campaign
title: Campos de identidad de eventos de journeySteps
description: Campos de identidad de eventos de journeySteps
badge: label="Heredado" type="Informative"
exl-id: 9c0ff38f-51dd-40bd-8c19-d142b9c23308
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '113'
ht-degree: 58%
---
# Campos de identidad de eventos de journeySteps {#sharing-identity-fields}


>[!CAUTION]
>
>¿**Busca Adobe Journey Optimizer**? Haga clic [aquí](https://experienceleague.adobe.com/es/docs/journey-optimizer/using/ajo-home){target="_blank"} para obtener la documentación de Journey Optimizer.
>
>
>_Esta documentación hace referencia a materiales de Journey Orchestration heredados que han sido reemplazados por Journey Optimizer. Póngase en contacto con su equipo de cuentas si tiene alguna pregunta sobre el acceso a Journey Orchestration o Journey Optimizer._


Este mixin es específico de journeyStepEvent: este evento está relacionado con el recorrido y no tiene el identityMap, que describe la identidad del perfil, si la hay.

Para journeyStepEvent, también es necesario añadir campos relacionados con la identidad:

## profileID

Identificador de perfil

Tipo: cadena

## profileNamespace

Área de nombres de identificador de perfil

Tipo: cadena
