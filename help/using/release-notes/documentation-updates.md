---
product: adobe campaign
title: Dokumentation – Aktualisierungen
description: Erfahren Sie mehr über die Aktualisierungen der Dokumentation
badge: label="Legacy" type="Informative"
feature: Journeys
role: User
level: Beginner
hide: true
exl-id: ac5d2cec-0b48-4863-afe3-19ac5f61c9fd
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
source-wordcount: '1013'
ht-degree: 100%
---
# Dokumentation – Aktualisierungen

Auf dieser Seite werden alle Aktualisierungen der Dokumentation für [!DNL Journey Orchestration] aufgelistet.
Lesen Sie auch die [Versionshinweise](../release-notes/release-notes.md) von [!DNL Journey Orchestration].

## Juli 2022 {#july-2022}

* In den Journey-Eigenschaften ist die Option **Profil-Zeitzone** jetzt standardmäßig deaktiviert. [Weitere Informationen](../building-journeys/timezone-management.md#timezone-from-profiles)
* In der Aktivität **Warten** ist die Option **Festes Datum** nicht mehr verfügbar. [Weitere Informationen](../building-journeys/wait-activity.md)

## Juni 2022 {#june-2022}

* Auf [dieser Seite](../building-journeys/query-examples.md) wurden neue Abfragebeispiele hinzugefügt.

## März 2022 {#march-2022}

* Es wurde ein Beispiel hinzugefügt, das erläutert, wie im Ausdruckseditor ein Ausdruck als Standardwert hinzugefügt wird. [Weitere Informationen](../expression/field-references.md#default-value)

## Februar 2022 {#feb-2022}

* Die Dokumentationsseiten der Funktionen [replace](../functions/functionreplace.md#example_2) und [replaceAll](../functions/functionreplaceall.md#example) wurden mit zusätzlichen Informationen und Beispielen zum Zielparameter aktualisiert.
* Auf der Seite [Operatoren](../expression/operators.md#important-notes) wurden Best Practices hinzugefügt.

## September 2021

* Die folgenden Funktionsseiten wurden aktualisiert: [sethours](../functions/functionsethours.md), [getListItem](../functions/functiongetlistitem.md), [inSegment](../functions/functioninsegment.md)
* Die folgenden Funktionen wurden hinzugefügt: [filter](../functions/functionfilter.md), [intersect](../functions/functionintersect.md), [toDateOnly](../functions/functiontodateonly.md)
* Der Datentyp „dateOnly“ wurde in der Dokumentation zum Ausdruckseditor hinzugefügt. [Weitere Informationen](../expression/data-types.md)
* Es wurden Details zur Aufbewahrungsfrist im Cache für benutzerdefinierte Aktionen hinzugefügt. [Weitere Informationen](../datasource/external-data-sources.md#section_wjp_nl5_nhb)
* Es wurden Informationen zu Standard-Ports für benutzerdefinierte Aktionen hinzugefügt. [Weitere Informationen](../action/url-configuration.md)
* Es wurden häufig verwendete Beispiele zur Abfrage von Journey-Schrittereignissen im Data Lake hinzugefügt. [Weitere Informationen](../building-journeys/query-examples.md)

## August 2021

* Das Konfigurationsverfahren für benutzerdefinierte Aktionen mit dynamischen URL-Pfaden und dynamischen Headern wurde aktualisiert. [Weitere Informationen](../action/url-configuration.md)
* Es wurde ein Abschnitt über Funktionen zur Barrierefreiheit hinzugefügt. [Weitere Informationen](../about/user-interface.md#accessibility)
* Es wurde ein Abschnitt über Methoden zur Segmentauswertung hinzugefügt. [Weitere Informationen](../segment/about-segments.md#evaluation-method-in-journey-orchestration)

## März 2021 {#march-2021}

* Wir haben das vollständige Verfahren zur Erstellung von Testprofilen in Adobe Experience Platform detailliert beschrieben. [Weitere Informationen](../building-journeys/creating-test-profiles.md).

## Januar 2021 {#january-2021}

* Es wurden Best Practices für das Auslösen einer Journey gleichzeitig mit der Erstellung eines Profils hinzugefügt. [Weitere Informationen](../about/limitations.md#journeys-limitation-profile-creation).

## Oktober 2020 {#october-2020}

* Es wurden Informationen zum Konfigurieren einer Zeitüberschreitung für ein Ereignis hinzugefügt. [Weitere Informationen](../building-journeys/event-activities.md#listening-to-events-during-a-specific-time).

## September 2020 {#september-2020}

* Der Abschnitt mit der Beschreibung der Benutzeroberfläche wurde aktualisiert, um das neue Menü **App Selector** anzuzeigen. [Weitere Informationen](../about/user-interface.md)
* Es wurde eine Notiz zu den neuen, nicht wiederkehrenden Versionen von segmentbasierten Journeys hinzugefügt.

## August 2020 {#august-2020}

* Es wurden Informationen zum Sortieren und Auswählen der Spalten hinzugefügt, die in der Segmentliste angezeigt werden sollen. [Weitere Informationen](../building-journeys/segment-qualification-events.md)
* Es wurden Informationen zum Kopieren des Namens und der ID eines Segments hinzugefügt, nachdem es ausgewählt wurde. [Weitere Informationen](../building-journeys/segment-qualification-events.md)
* Vorkommen von Experience Platform wurden auf den verschiedenen Seiten harmonisiert.

## Juli 2020 {#july-2020}

* Der Bereich „Ereignisaktivitäten“ wurde für jede Art von Ereignis in spezifische Unterbereiche umstrukturiert. [Weitere Informationen](../building-journeys/event-activities.md)
* Es wurden Best Practices hinzugefügt, um eine Überlastung durch Segmentqualifikation zu vermeiden. [Weitere Informationen](../building-journeys/segment-qualification-events.md#speed-segment-qualification)
* Es wurde ein Hinweis hinzugefügt, der erklärt, wie eine Journey nach einem Fehler in einer Aktion oder Bedingung fortgesetzt werden kann. [Weitere Informationen](../about/troubleshooting.md#section_h3q_kqk_fhb)
* Es wurde ein neuer Abschnitt zu den Alpha-Funktionen hinzugefügt, die von einer begrenzten Anzahl von Kunden getestet werden.
* Es wurde ein neuer Abschnitt zur Integration mit Intelligent Services hinzugefügt. [Weitere Informationen](../ai-services/ai-services-overview.md)
* Es wurde ein neuer Abschnitt zur Erstellung von Testprofilen hinzugefügt. [Weitere Informationen](../building-journeys/testing-the-journey.md)
* Es wurden Informationen zur Verwendung des Knotens **[!UICONTROL SegmentQualification]** in einer Journey-Bedingung oder Aktion hinzugefügt. [Weitere Informationen](../building-journeys/segment-qualification-events.md)
* In der Transaktionsnachricht und Ereignisveröffentlichung in Campaign wurde ein Hinweis hinzugefügt. Siehe [Arbeiten mit Adobe Campaign](../action/working-with-adobe-campaign.md) und [Verwenden von Adobe Campaign-Aktionen](../building-journeys/using-adobe-campaign-actions.md).
* Es wurden Informationen zu den Prüfungen hinzugefügt, die beim Testen der URL der Campaign Standard-Instanz durchgeführt werden. [Weitere Informationen](../action/working-with-adobe-campaign.md)
* Es wurden Informationen zur Kompatibilität von Reaktionsereignissen mit den auf AWS- oder Azure-Servern gehosteten Campaign Standard-Instanzen hinzugefügt. [Weitere Informationen](../building-journeys/reaction-events.md)
* Es wurde ein Hinweis hinzugefügt, dass eine Begrenzungsregel eingerichtet werden muss, wenn mit Transaktionsnachrichten von Campaign Standard gearbeitet wird. [Weitere Informationen](../action/working-with-adobe-campaign.md)
* Es wurde ein Hinweis zur Generierung echter Ereignisse hinzugefügt, wenn Ereignisse im Testmodus ausgelöst werden. [Weitere Informationen](../building-journeys/testing-the-journey.md#firing_events)

## Juni 2020 {#june-2020}

* Es wurden Informationen darüber hinzugefügt, wie die Aufbewahrungsfrist im Cache des Tokens für eine benutzerdefinierte Authentifizierungsdatenquelle geändert werden kann. [Weitere Informationen](../datasource/external-data-sources.md#section_wjp_nl5_nhb)
* Screenshots und Text wurden aktualisiert, um der Umbenennung des Journey-Status **[!UICONTROL Beendet]** Rechnung zu tragen, der nun **[!UICONTROL Geschlossen (kein Eintritt)]** heißt.
* Es wurden Informationen zur Definition der Sprache der Benutzeroberfläche hinzugefügt. [Weitere Informationen](../about/user-interface.md)
* Die Liste der Status der Journey eines Kontakts wurde in den Bereich [Testmodusprotokolle](../building-journeys/testing-the-journey.md#viewing_logs) verschoben.

## April 2020 {#april-2020}

* Es wurde ein neuer Abschnitt zur Schemadefinition für Erlebnisereignisse hinzugefügt, der Benutzern bei der Konfiguration ihres ersten Ereignisses hilft. [Weitere Informationen](../event/experience-event-schema.md)
* Die Startseite für die [!DNL Journey Orchestration]-Dokumentation wurde um weitere nützliche Links ergänzt. [Weitere Informationen](../../journey-orchestration-home.md)

## März 2020 {#march-2020}

* Parameterbeschreibungen für _actionExecutionErrors_ und _fetchErrors_ wurden im Abschnitt über Testprotokolle hinzugefügt – [Weitere Informationen](../building-journeys/testing-the-journey.md#viewing_logs)
* Die Beschränkungen für in Journeys verwendete benutzerdefinierte Aktionen wurden aktualisiert. Sie können auch das **[!UICONTROL URL-Feld]** und die **[!UICONTROL Authentifizierungsparameter]** ändern. [Weitere Informationen](../action/about-custom-action-configuration.md)
* Es wurden neue Einträge für die kontextuelle Hilfe hinzugefügt. Der Payload-Bereich für die benutzerdefinierte Authentifizierung (in Aktionen und Datenquellen) enthält jetzt ein Hilfesymbol, das auf diesen [Abschnitt](../datasource/external-data-sources.md#section_wjp_nl5_nhb) verweist.
* Geschlossene Journeys können jetzt gestoppt werden. [Weitere Informationen](../building-journeys/using-the-journey-designer.md)
* Der Abschnitt zur Beschreibung der Benutzeroberfläche wurde neu strukturiert. [Weitere Informationen](../about/user-interface.md)
* Die Auslösung mehrerer Ereignisse wurde dem Abschnitt „Testmodus“ hinzugefügt. [Mehr dazu](../building-journeys/testing-the-journey.md#firing_events)
* Der Abschnitt „Testmodus“ wurde hinsichtlich des neuen Parameters **[!UICONTROL Wartezeit im Test]** aktualisiert. [Weitere Informationen](../building-journeys/testing-the-journey.md)
* Der Abschnitt „Testprotokoll“ wurde mit Fehlercodes und Antworten für externe Aufrufe aktualisiert. [Weitere Informationen](../building-journeys/testing-the-journey.md#viewing_logs)
* Das Zeitzonen-Management ist jetzt gebündelt im Panel der Journey-Eigenschaften verfügbar. Mehr dazu [hier](../building-journeys/changing-properties.md#timezone) und [hier](../building-journeys/timezone-management.md)
* Der Abschnitt „Journey-Designer“ wurde aktualisiert, um die jüngsten Verbesserungen widerzuspiegeln. [Weitere Informationen](../building-journeys/using-the-journey-designer.md)
* Die Beschreibung der Benutzeroberfläche wurde mit Informationen zur kontextuellen Hilfe aktualisiert. [Weitere Informationen](../about/user-interface.md#section_ksq_zr1_ffb)
* Beim Durchsuchen von **XDM-Feldern** wird jetzt der Benutzername angezeigt. Die entsprechenden Abschnitte wurden aktualisiert. [Weitere Informationen](../about/user-interface.md#friendly-names-display)

## Februar 2020 {#february-2020}

* Der Abschnitt mit den Tastaturbefehlen wurde aktualisiert. Mit dem Tastaturbefehl **C** können Sie in allen Listenbildschirmen ein neues Element erstellen. [Weitere Informationen](../about/user-interface.md#section_ksq_zr1_ffb)
* Die Übersichtsseiten für [Datenquellen](../datasource/about-data-sources.md) und [Aktionen](../action/action.md) wurden verbessert.

## Januar 2020 {#january-2020}

* Für [Erlebnisereignisse](../datasource/adobe-experience-platform-data-source.md) und [Segmente](../functions/functioninsegment.md) wurden Abrufbeschränkungen hinzugefügt.
  <!--* The [getBestSendTime documentation](../functions/functiongetbestsendtime.md) has been updated.-->

## Dezember 2019 {#december-2019}

* Alle Screenshots wurden entsprechend den Änderungen der Benutzeroberfläche aktualisiert.
* Der Abschnitt „Testmodus“ wurde aktualisiert. [Weitere Informationen](../building-journeys/testing-the-journey.md)
  <!--* A warning has been added in the [email send time optimization](../building-journeys/wait-activity.md) and [predictive fatigue scores](../ai-services/leveraging-fatigue-scores.md) sections. These capabilities are only available to customers who use the [Adobe Experience Platform Data Connector](https://experienceleague.adobe.com/docs/campaign-standard/using/integrating-with-adobe-cloud/adobe-experience-platform/data-connector/aep-about-data-connector.html?lang=de).-->
* Gestoppte Journeys können nun gelöscht werden. Die entsprechenden Seiten in der Dokumentation wurden aktualisiert.
* Wenn in einer Journey Probleme erkannt werden, werden nun zwei Farben angezeigt. Rot steht für Fehler und orange für Warnungen. [Weitere Informationen](../about/troubleshooting.md)
* Der Abschnitt zum erweiterten Ausdruckseditor wurde aktualisiert. [Weitere Informationen](../expression/expressionadvanced.md).
* Die Abschnitte [Bedingte Anweisung](../expression/conditional-instruction.md) und [Verwaltung von Sammlungen](../expression/collection-management-functions.md) wurden verschoben und aktualisiert.
* Der Abschnitt [Funktionen](../expression/functions.md) wurde um neue Beispiele ergänzt.
* Die Dokumentation für die Funktion [toDateTime](../functions/functiontodatetime.md) wurde aktualisiert, um Änderungen an der Zeitzonensyntax widerzuspiegeln.
