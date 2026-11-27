---
product: adobe campaign
title: Erste Schritte
description: Entdecken Sie die wichtigsten Schritte zum Einrichten von Journey-Orchestrierung und zum Aufbau Ihrer ersten Journey.
badge: label="Legacy" type="Informative"
feature: Journeys
role: User
level: Beginner
exl-id: fe7bb5fe-7b5e-46da-8ef8-ae9401522c03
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
source-wordcount: '381'
ht-degree: 100%
---
# Erste Schritte{#concept_y4b_4qt_52b}


>[!CAUTION]
>
>**Sie möchten mehr über Adobe Journey Optimizer erfahren**? Klicken Sie [hier](https://experienceleague.adobe.com/de/docs/journey-optimizer/using/ajo-home){target="_blank"}, um auf die Journey Optimizer-Dokumentation zuzugreifen.
>
>
>_Diese Dokumentation bezieht sich auf veraltete Journey Orchestration-Materialien, die durch Journey Optimizer ersetzt wurden. Wenden Sie sich an Ihr Accountteam, wenn Sie Fragen zu Ihrem Zugriff auf Journey Orchestration oder Journey Optimizer haben._




Bei [!DNL Journey Orchestration] gibt es zwei Arten von Benutzern, die jeweils eigene Aufgaben erledigen: den **technischen Anwender** und den **Business-Anwender**. Der Benutzerzugriff wird mithilfe von Produktprofilen und Berechtigungen verwaltet. Informationen zum Konfigurieren des Benutzerzugriffs finden Sie auf [dieser Seite](../about/access-management.md).

Im Folgenden finden Sie die wichtigsten Schritte zum Konfigurieren und Verwenden von [!DNL Journey Orchestration]:

1. **Ereignis konfigurieren**

   Sie müssen die erwarteten Informationen sowie deren Verarbeitungsmethode definieren. Die Konfiguration ist obligatorisch. Dieser Schritt wird von einem **technischen Anwender** ausgeführt.

   Weitere Informationen hierzu finden Sie auf [dieser Seite](../event/about-events.md).

   ![](../assets/journey7.png)

1. **Konfigurieren der Datenquelle**

   Sie müssen eine Verbindung zu einem System definieren, um zusätzliche Informationen abrufen zu können, die bei Ihren Journeys verwendet werden (z. B. in Ihren Bedingungen). Außerdem wird zur Bereitstellungszeit eine integrierte Adobe Experience Platform-Datenquelle konfiguriert. Dieser Schritt ist nicht erforderlich, wenn Sie ausschließlich Daten aus den Ereignissen Ihrer Journey nutzen. Dieser Schritt wird von einem **technischen Anwender** ausgeführt.

   Weitere Informationen hierzu finden Sie auf [dieser Seite](../datasource/about-data-sources.md).

   ![](../assets/journey22.png)

1. **Konfigurieren einer Aktion**

   Wenn Sie zum Versand Ihrer Nachrichten ein Drittanbietersystem verwenden möchten, müssen Sie dessen Verbindung zu [!DNL Journey Orchestration] konfigurieren. Weitere Informationen finden Sie auf [dieser Seite](../action/about-custom-action-configuration.md).

   Wenn Sie Adobe Campaign Standard zum Senden von Nachrichten verwenden, müssen Sie die native Aktion konfigurieren. Weitere Informationen finden Sie auf [dieser Seite](../action/working-with-adobe-campaign.md).

   Diese Schritte werden von einem **technischen Anwender** ausgeführt.

   ![](../assets/custom2.png)

1. **Gestalten einer Journey**

   Kombinieren Sie die verschiedenen Ereignis-, Orchestrierungs- und Aktionsaktivitäten, um mehrstufige kanalübergreifende Szenarien zu erstellen. Dieser Schritt wird von einem **Business-Anwender** ausgeführt.

   Weitere Informationen hierzu finden Sie auf [dieser Seite](../building-journeys/journey.md).

   ![](../assets/journeyuc2_24.png)

1. **Testen und Veröffentlichen der Journey**

   Sie müssen die Journey validieren und aktivieren. Dieser Schritt wird von einem **Business-Anwender** ausgeführt.

   Weitere Informationen dazu finden Sie auf den Seiten [Testen der Journey](../building-journeys/testing-the-journey.md) und [Veröffentlichen der Journey](../building-journeys/publishing-the-journey.md).

   ![](../assets/journeyuc2_32bis.png)

1. **Überwachen Ihrer Journey**

   Verwenden Sie die dedizierten Reporting-Tools, um zu messen, ob Ihre Journey effektiv ist. Dieser Schritt wird von einem **Business-Anwender** ausgeführt.

   Weitere Informationen hierzu finden Sie auf [dieser Seite](../reporting/about-journey-reports.md).

   ![](../assets/dynamic_report_journey_12.png)
