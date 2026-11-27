---
product: adobe campaign
title: isNotEmpty
description: Erfahren Sie mehr über die Funktion „isNotEmpty“
badge: label="Legacy" type="Informative"
feature: Journeys
role: Developer
level: Experienced
exl-id: 32bb3d72-7abe-4220-acae-f19a09f83657
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
feature_v2:
  - id: 7de3230f-9523-5ba5-8d5c-2313288b27ef
    internal-label: Journeys
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '37'
ht-degree: 100%
---
# isNotEmpty {#isNotEmpty}

Gibt „true“ zurück, wenn die Zeichenfolge im Parameter nicht leer ist.

## Kategorie

Zeichenfolge

## Funktionssyntax

`isNotEmpty(<parameters>)`

## Parameter

* string

## Signatur und zurückgegebener Typ

`isNotEmpty(<string>)`

Gibt einen booleschen Wert zurück.

## Beispiel

`isNotEmpty("")`

Gibt „false“ zurück.

`isNotEmpty("hello")`

Gibt „true“ zurück.
