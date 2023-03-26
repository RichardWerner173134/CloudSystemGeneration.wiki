# Grundlagen in der Azure Cloud

Der Nutzer der Anwendung sollte ausgewählte Konzepte im Umgang mit Cloud-Systemen verstehen. Zuerst werden hier Konzepte erklärt, die vom Cloudanbieter unabhängig sind. Danach werden die Azure-spezifische Grundlagen erläutert. 

## Ressource

Sucht man nach Erklärungen und Definitionen von Clouds, trifft man unweigerlich auf den Begriff "Ressource". Dieser stellt ein zentrales Konzept in Cloudsystemen dar. 
In Cloudsystemen bezeichnet man eine Entität als Ressource, wenn sie durch den Cloudanbieter verwaltet wird. Diese Definition ist sehr allgemein und kann sehr viele Entitäten einschließen: ein virtueller Computer, ein Speicherkonto oder ein Servicebus sind Beispiele dafür. 
Solche Ressourcen sind hierarchisch organisiert. Der Cloudanbieter gibt Entwicklern Schnittstellen, um diese Ressourcen zu verwalten.

## Klassifizieren von Clouds

Cloudsysteme können in verschiedenen Hinsichten klassifiziert werden. Eine ausführliche Erklärung von Microsoft ist [hier](https://azure.microsoft.com/de-de/resources/cloud-computing-dictionary/what-is-cloud-computing) zu finden.

### Cloudtechnologien für Entwickler von Microservices

Die Frage nach der Entscheidung, ob ein Problem eher mit einem monolithischem System oder in einem Microservice-System gelöst werden soll, soll hier nicht beantwortet werden. Jedoch geht der Trend klar in Richtung Microservicearchitektur. Cloudsysteme bieten für Implementierungen von Cloudsystemen mittlerweile viele Unterstützungstools und Hilfestellungen.

Nach starker Vereinfachung kann man Microservice-Komponenten in drei Hauptkomponentenklassen unterteilen:

* Compute: Services, die etwas berechnen
* Datenspeicher: Services, die etwas speichern
* Messagingtechnologien: Services, die anderen Services erlauben, miteinander zu kommunizieren 

Eine ausführliche Beschreibung findet man [hier](https://learn.microsoft.com/de-de/azure/architecture/guide/)

## Grundlagen Azure

### Ressourcenorganisation

Ressourcen müssen auch in Azure verwaltet werden. Die dabei auftauchenden Begriffe werden nun erläutert.

Eine **Ressource** muss hierarchisch einer **Ressourcengruppe** untergeordnet sein. Eine Ressourcengruppe kann mehrere Ressourcen beinhalten und bildet für diese Ressourcen einen logischen Container. Eine Ressourcengruppe ist einer **Subscription** zugeordnet. Ein Microsoft Azure Konto kann mehrere Subscriptions enthalten. Alle in einer Subscription anfallenden Kosten werden zusammen abgerechnet. Eine **Verwaltungsgruppe** kann mehrere Subscriptions enthalten. 

![](images/ResourceHierarchy.png)

So könnte beispielsweise eine Verwaltungsgruppe für das gedachte ProjektX existieren. Dazu könnte es drei Subscriptions geben: DEV, INT und PROD. Für jede Subscription könnte eine Ressourcengruppe mit je 3 Ressourcen zugeordnet sein. Dieses Beispiel würde so aussehen:

![](images/ResourceHierarchyExample.png)

Für die Verwendung der Anwendung ist diese obere Ebene der Verwaltungsgruppen nicht relevant, da die kostenlosen Lizenzen auf Ebene der Subscription arbeiten. Eine ausführliche Beschreibung ist [hier](https://learn.microsoft.com/de-de/azure/cloud-adoption-framework/ready/azure-setup-guide/organize-resources) zu finden.

### Azure Resource Manager

Der Azure Resource Manager ist eine Schnittstelle und arbeitete immer mit einer verwendeten Subscription. Innerhalb dieser Subscription bildet der Azure Resource Manager eine Schnittstelle, über der der Entwickler Ressourcen anlegen, manipulieren oder löschen kann. Zu den am meisten genutzten Werkzeugen, die mit dem Azure Resource Manager interagieren, zählen die Azure CLI, das Azure Portal, eine REST-Api und die Azure Powershell. Erhält der Azure Resource Manager Anfragen zum Anlegen, Manipulieren oder Löschen einer Ressource, werden diese in einem abzuarbeitenen Stapel hinzugefügt und nacheinander abgearbeitet.

[Hier](https://learn.microsoft.com/de-de/azure/cloud-adoption-framework/get-started/how-azure-resource-manager-works) findet man ausführlichere Informationen zum Azure Resource Manager.

### Ausgewählte Ressourcen

TODO Compute Ressource, Bsp Azure Function App + zure Function
TODO Messaging Ressource, Bsp Servicebus

