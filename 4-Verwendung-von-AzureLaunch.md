# Ausführung der Jar

Die Anwendung wird über die Kommandozeile ausgeführt. Dazu ist die ausführbare Datei als Archiv von [hier](https://github.com/RichardWerner173134/AzureLaunch/actions) herunterzuladen. Der Link führt auf die Github-Actions Pipelines dieses Projektes. Man kann den neuesten Pipeline-Run auswählen und das Artifakt herunterladen. 

Die im Archiv enthaltene `jar` wird gestartet über folgenden Befehl:
`java -jar GenerationProject-exec.jar --dest=<path-to-inputfile.json>` 

Die Anwendung nimmt eine Json-Datei als Input, die die anzulegenden Azure-Resourcen als Verbindungsgraphen beschreibt. Der Parameter `--dest` ist dabei immer erforderlich und ist als absoluter Pfad anzugeben.

# Format des Inputfiles

Um die Anwendung auszuführen, muss zuerst eine `json` Datei erstellt werden. Die Datei hat 3 Bestandteile:
* appConfig: Konfigurationen, die die Programmausführung beeinflusst
* azAccount: Konfigurationen, die für alle Ressourcengenerierungen benötigt werden 
* graph: Anzulegende Komponenten, dargestellt als Graph

## appConfig

In diesem Objekt ist aktuell nur der Deploymentmodus enthalten. 

| Attribut | Typ | Erforderlich | 
|-------|---------|-------------|
| localDeploymentOnly | boolean | ja |

### localDeploymentOnly

| Wert | Bedeutung |
|------|-----------|
| true | Azure FunctionApp Ressourcen werden nicht in der Cloud deployed, sondern nur lokal generiert und gestartet |
| false | Azure FunctionApp Ressourcen werden in der Cloud deployed |

## azAccount

In diesem Block sind Attribute enthalten, die bei jeder Ausführung erforderlich sind. Deren Werte werden für alle Ressourcen des Deployments benötigt.

| Attribut | Typ | Erforderlich | 
|-------|---------|-------------|
| resourceGroupName | String | ja |
| resourceGroupLocation | String | ja |
| appServicePlanName | String | ja |
| servicePrincipalName | String | ja |

### resourceGroupName, appServicePlanName, servicePrincipalName

Die Anwendung verwendet diese Werte, um Azure Ressourcen mit diesem Namen anzulegen. Deshalb müssen die Regeln für Ressourcenbezeichnungen beachtet werden. Es wird empfohlen, sich eine Strategie für die Bezeichnung der Ressourcen auszudenken.

[Hier](resourceGroupName) gibt es ausführlichere Informationen dazu. 

### resourceGroupLocation

Der String muss in der Menge der von Azure unterstützten Regionen enthalten sein. Um diese abzufragen, führe folgenden Befehl in Powershell aus:
`Get-AzLocation | select displayname, location`

Empfohlene Standardwerte sind: `westus` oder `europe`. Jeder Wert repräsentiert ein Azure Rechencenter, welches die Ressourcen als Hardware zur Verfügung stellt.

## graph

Dieser Block enthält zwei Objekte:
* nodes
* edges

### nodes

Dieser Block enthält eine Liste von Knoten, die jeweils eine anzulegende Ressource repräsentieren. Ein Knoten ist jeweils ein Objekt, das einen frei wählbaren Namen und den Typ der Ressource enthält.

Ein Beispielknoten sieht so aus:
```json
{
  "name": "sub0001",
  "type": "Microsoft.ServiceBus/namespaces/topics/Subscriptions"
}
```

Die aktuell verfügbaren Knotentypen sind:

| Resourcename            | ResourceType                                         |
|-------------------------|------------------------------------------------------|
| Servicebus Subscription | Microsoft.ServiceBus/namespaces/topics/Subscriptions |
| Servicebus Queue        | Microsoft.ServiceBus/namespaces/queues               |
| Function App            | Microsoft.Web/sites                                  |

Zu beachten ist, dass Knoten vom Typ Function App eine Codegeneration mit anschließendem Deployment zur Folge haben während alle anderen Knotentypen lediglich ein normales Deployment auslösen.
Ausführlichere Informationen zu den verwendeten Typen findet man [hier](/3-Grundlagen-in-der-Azure-Cloud.md).

### edges

Dieser Block enthält eine Liste von Kanten, die jeweils eine Verbindung von zwei Knoten repräsentiert. Jeder hier verwendete Knoten muss im Block `nodes` als `name` eines Knotens zu finden sein.

Eine Kante hat 3 Bestandteile:
* node1
* node2
* type

Ein Beispielknoten sieht so aus:

```json
{
  "node1": "sub0001",
  "node2": "rwmyfuncapp0001",
  "type": "read"
}
```

Der `type` gibt die Art der Verbindung an. Die Verbindung kann entweder eine Non-Compute und eine Compute Komponente verbinden oder zwei Compute Komponenten.
Es ist nicht möglich, zwei Non-Compute Komponenten zu verbinden. 

Der Wert des Attributs `type` muss also je nach Typ der `nodes` gewählt werden:

| Kante enthält | `type` | Bedeutung | Unterstützt in aktuelle Version | 
|-----|--------|---------|---------|
| `Compute` und `Compute` | http-get | Http-Get-Client für `node1`, Http-Get-Endpunkt für `node2` | ja |
| `Compute` und `Compute` | http-post | Http-Post-Client für `node1`, Http-Post-Endpunkt für `node2`  | ja |
| `Compute` und `Non-Compute` | read | Trigger für `Compute` Ressource | ja |
| `Compute` und `Non-Compute` | write | Bindung für `Compute` Ressource | nein |