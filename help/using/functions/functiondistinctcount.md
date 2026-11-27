---
product: adobe campaign
title: distinctCount
description: Obtenga información sobre la función distinctCount
badge: label="Heredado" type="Informative"
exl-id: b7844bce-1286-4d9e-b9e6-619c2d467c91
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '51'
ht-degree: 33%
---
# distinctCount{#distinctCount}

Cuenta el número de valores diferentes e ignora los valores nulos.

## Categoría

Agregación

## Sintaxis de función

`distinctCount(<listAny>)`

## Parámetros

| Parámetro | Tipo |
|-----------|------------------|
| Lista | listString |
| Lista | listBoolean |
| Lista | listInteger |
| Lista | listDecimal |
| Lista | listDuration |
| Lista | listDateTime |
| Lista | listDateTimeOnly |
| Lista | listDateOnly |

## Firma y tipo devuelto

`distinctCount(<listAny>)`

Devuelve un entero.

## Ejemplo

`distinctCount([10,2,10,null])`

Devuelve 2.
