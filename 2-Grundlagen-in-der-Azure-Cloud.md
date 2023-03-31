Der Nutzer von AzureLaunch sollte ausgewählte Konzepte im Umgang mit Cloud-Systemen verstehen. Zuerst werden hier Konzepte erklärt, die vom Cloudanbieter unabhängig sind. Danach werden die Azure-spezifische Grundlagen erläutert. 

# Grundlagen - Cloud

## Ressource

Sucht man nach Erklärungen und Definitionen von Clouds, trifft man unweigerlich auf den Begriff "Ressource". Dieser stellt ein zentrales Konzept in Cloudsystemen dar. 
In Cloudsystemen bezeichnet man eine Entität als Ressource, wenn sie durch den Cloudanbieter verwaltet wird. Diese Definition ist sehr allgemein und kann sehr viele Entitäten einschließen: ein virtueller Computer, ein Speicherkonto oder ein Servicebus sind Beispiele dafür. 
Solche Ressourcen sind hierarchisch organisiert. Der Cloudanbieter bietet Entwicklern Schnittstellen an, um diese Ressourcen zu verwalten.

## Klassifizieren von Clouds

Cloudsysteme können in verschiedenen Hinsichten klassifiziert werden. Eine ausführliche Erklärung von Microsoft ist [hier](https://azure.microsoft.com/de-de/resources/cloud-computing-dictionary/what-is-cloud-computing) zu finden.

## Cloudtechnologien für Entwickler von Microservices

Die Frage nach der Entscheidung, ob ein Problem eher mit einem monolithischem System oder in einem Microservice-System gelöst werden soll, soll hier nicht beantwortet werden. Sicher ist aber, dass viele wiederkehrende Probleme elegant mit einem Microservice-Ansatz gelöst werden können. Da es mittlerweile eine Vielzahl von Cloudanbietern gibt, die alle ähnliche Problemfelder behandeln, lassen sich Muster im Design von Cloudstrukturen erkennen.

Nach starker Vereinfachung kann man Microservice-Komponenten in drei Gruppen unterteilen:

* Compute: Services, die etwas berechnen
* Datenspeicher: Services, die etwas speichern
* Messagingtechnologien: Services, die anderen Services erlauben, miteinander zu kommunizieren 

Eine ausführliche Beschreibung findet man [hier](https://learn.microsoft.com/de-de/azure/architecture/guide/).

# Grundlagen - Azure

## Ressourcenorganisation

Nun soll konkret die Ressourcenverwaltung von Azure erläutert werden.

Eine **Ressource** muss hierarchisch einer **Ressourcengruppe** untergeordnet sein. Eine Ressourcengruppe kann mehrere Ressourcen beinhalten und bildet für diese Ressourcen einen logischen Container. Eine Ressourcengruppe ist einer **Subscription** zugeordnet. Ein Microsoft Azure Konto kann mehrere Subscriptions enthalten. Alle in einer Subscription anfallenden Kosten werden zusammen abgerechnet. Eine **Verwaltungsgruppe** kann mehrere Subscriptions enthalten. 

![Schema Resourcenstruktur](images/ResourceHierarchy.png)

So könnte beispielsweise eine Verwaltungsgruppe für das gedachte ProjektX existieren. Dazu könnte es drei Subscriptions geben: DEV, INT und PROD. Für jede Subscription könnte eine Ressourcengruppe mit je 3 Ressourcen zugeordnet sein. Dieses Beispiel würde so aussehen:

![Beispiel Resourcenstruktur](images/ResourceHierarchyExample.png)

Für die Verwendung von AzureLaunch ist diese obere Ebene der Verwaltungsgruppen nicht relevant, da die kostenlosen Lizenzen auf Ebene der Subscription arbeiten. Eine ausführliche Beschreibung zur Organisation von Ressourcen in Ressourcengruppen ist [hier](https://learn.microsoft.com/de-de/azure/cloud-adoption-framework/ready/azure-setup-guide/organize-resources) zu finden. 

## Azure Resource Manager

Der Azure Resource Manager ist eine Schnittstelle und arbeitete immer in Konjunktion mit einer verwendeten Subscription. Innerhalb dieser Subscription bildet der Azure Resource Manager eine Schnittstelle, über die der Entwickler Ressourcen anlegen, manipulieren oder löschen kann. Zu den am meisten genutzten Werkzeugen, die mit dem Azure Resource Manager interagieren, zählen die [Azure CLI](https://learn.microsoft.com/de-de/cli/azure/what-is-azure-cli), das [Azure Portal](https://portal.azure.com), eine REST-Api und die [Azure Powershell](https://learn.microsoft.com/de-de/powershell/azure/install-az-ps?view=azps-9.5.0). Erhält der Azure Resource Manager Anfragen zum Anlegen, Manipulieren oder Löschen einer Ressource, werden diese in einem abzuarbeitenen Stapel hinzugefügt und nacheinander abgearbeitet.

[Hier](https://learn.microsoft.com/de-de/azure/cloud-adoption-framework/get-started/how-azure-resource-manager-works) findet man ausführlichere Informationen zum Azure Resource Manager.

## Ausgewählte Ressourcen

Für die Verwendung von AzureLaunch muss der Nutzer nicht jeden Ressourcentyp kennen. Um als Einsteiger-Cloudentwickler möglichst schnell und einfach zu einem funktionierenden Zwischenergebnis zu gelangen, bietet sich die Entwicklung von Azure Functionapps mit Trigger und Bindungen an. Dabei beruht das Konzept von Azure Functionapps auf einer [Serverless Computing Strategie](https://azure.microsoft.com/de-de/resources/cloud-computing-dictionary/what-is-serverless-computing). 

Azure Functionapps sind Serveranwendungen, die Azure Functions enthalten. Azure Functions sind Codeabschnitte, die zu definierten Zeitpunkten ausgeführt werden. Dem Entwickler wird bei der Entwicklung solcher Functions sehr viel Arbeit abhenommen. Der Begriff Serverless meint dabei jedoch nicht, dass es keinen Server gibt, sondern dass die Verwaltung und Konfiguration des Servers beinahe unsichtbar ist und sich der Entwickler auf die Geschäftslogik konzentrieren kann.

Wann eine solche Funktion ausgeführt wird, ist über Trigger festgelegt. Ein Trigger kann verschiedenartig sein: eine Messagingkomponente, auf der eine Nachricht landet; ein Timer, welcher in definierten Zeitabständen auslöst oder eine Http-Schnittstelle, die aufgerufen wird. Aufgaben diesen Typs werden von Azure als Trigger bezeichnet. 

Häufig muss eine Serveranwendung nicht nur aufgerufen werden und rechnen, sondern auch schreibend auf andere Komponenten zugreifen: Ein Event auslösen, eine Nachricht auf eine Messagingkomponente legen oder ein Element in eine Datenbank schreiben. Solche Aufgaben werden von Azure als Bindung aufgefasst.

Für Trigger und Bindungen bietet Azure einfach und schnell zu implementierende Lösungen an. Ausführlichere Informationen zu Trigger und Bindungen findet man [hier](https://azure.microsoft.com/de-de/resources/cloud-computing-dictionary/what-is-serverless-computing).

AzureLaunch ermöglicht es, automatisch Functionapps und zugehörige Ressourcen zu generieren und zu deployen. Die Generierung von Bindungen ist aktuell noch nicht unterstützt. 

Folgende Trigger können bereits per AzureLaunch generiert werden: 

| Dienst            | Trigger                                         | 
|-------------------------|------------------------------------------------------|
| Servicebus | ServicebusTrigger - Publish Subscribe |
| Servicebus | ServicebusTrigger - Queue |
| HTTP | HttpTrigger - Get |
| HTTP | HttpTrigger - Post |

Im Kontext dieses Projektes werden Azure Functionapps und Azure Functions als Compute Ressourcen und alle anderen Ressourcen als Non-Compute Ressourcen bezeichnet.
