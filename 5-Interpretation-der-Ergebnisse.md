In diesem Kapitel wird beschrieben, welche Ergebnisse AzureLaunch dem Nutzer bietet und wie diese zu interpretieren sind.

# Überblick

Nachdem AzureLaunch korrekt gestartet und ausgeführt wurde stehen dem Nutzer verschiedene Informationen zur Verfügung, um die Ergebnisse zu bewerten und zu verstehen.

Auf der Kommandozeile wird während der Ausführung jeder Schritt in verkürzter Form dargestellt. Die Zwischenergebnisse sind in ausführlicher Form im `%temp%`-Verzeichnis in einer Log-Datei ausfgelistet. Außerdem sind in demselben Verzeichnis die generierten Functionapp-Projekte enthalten. Im Azure Portal kann sich der Nutzer die generierten Ergebnisse anschauen. Außerdem können die generierten Functionapps je nach Deploymentmodus lokal oder im Portal getestet werden.

Wir gehen für die Betrachtung der Ergebnisse davon aus, dass folgender Input verwendet wurde:

```json
{
	"appConfig": {
		"localDeploymentOnly": false
	},
	"azAccount": {
		"resourceGroupName": "example-resourcegroupname",
		"resourceGroupLocation": "westus",
		"appServicePlanName": "example-aspname",
		"servicePrincipalName": "example-serviceprincipal"
	},
	"graph": {
		"nodes": [
			{
				"name": "example-subscription",
				"type": "Microsoft.ServiceBus/namespaces/topics/Subscriptions"
			},
			{
				"name": "example-queue",
				"type": "Microsoft.ServiceBus/namespaces/queues"
			},
			{
				"name": "example-rwtutorial-funcapp1",
				"type": "Microsoft.Web/sites"
			},
			{
				"name": "example-rwtutorial-funcapp2",
				"type": "Microsoft.Web/sites"
			}
		],
		"edges": [
			{
				"node1": "example-subscription",
				"node2": "example-rwtutorial-funcapp1",
				"type": "read"
			},
			{
				"node1": "example-queue",
				"node2": "example-rwtutorial-funcapp1",
				"type": "read"
			},
			{
				"node1": "example-rwtutorial-funcapp1",
				"node2": "example-rwtutorial-funcapp2",
				"type": "http-get"
			}
		]
	}
}
```

Hier sind vier Komponenten angegeben: 
* 1 Servicebus, der per Publish-Subscript Nachrichten verteilen kann
* 1 Servicebus, der Nachrichten aus einer Queue verteilen kann
* 1 Functionapp, die beide Servicebusse konsumiert
* 1 Functionapp, die mit der anderen Functionapp über `http-get` verbunden ist

## Betrachtung der generierten Azure Ressourcen im Azure Portal

Das Azure Portal ist eine grafische Oberfläche, die dem Anwender erlaubt, alle Ressourcen zu verwalten. Ausführliche Informationen zum Azure Portal sind [hier](https://learn.microsoft.com/de-de/azure/azure-portal/azure-portal-overview) zu finden.

Das Azure Portal ist über folgende URL erreichbar: [portal.azure.com](http://portal.azure.com). Nachdem sich der Nutzer erfolgreich authentifiziert hat, sollte die Seite so aussehen:

![Azure Portal](images/azure-portal-home.PNG)

Die für die Verwendung von AzureLaunch wichtigen Untermenüs sind `Resource groups` und `Azure Active Directore`. Die Sidebar erlaubt eine freie Navigation innerhalb der Ressourcen und allen verfügbaren Azure-Services.

### Überprüfung der angegebenen Ressourcen

Für die Ausführung von AzureLaunch wurde ein Name für eine Ressourcengruppe angegeben. Um diese zu finden, navigiere zu `Resource groups`. Dort sind alle Ressourcengruppen in der aktiven Subscription angegeben. In der Übersicht sollte der angegebene Name `example-resourcegroupname` aufgeführt sein. Darüber hinaus gibt es in Azure Default-Ressourcengruppen, die hier zwar nicht verwendet wurden. Diese können ignoriert werden.
![Portal Resourcengruppen](images/demo-portal/demo-portal-resourcegroups.png) 

Per Klick auf die gewünschte Ressourcengruppe navigiert man zu einer Ansicht, die alle in dieser Ressourcengruppe vorhandenen Ressourcen auflistet. Hier sind unsere Servicebusse und unsere Functionapps enthalten.
![Angelegte Ressourcengruppe](images/demo-portal/demo-portal-resourcegroup-overview.PNG)

Zu beachten ist, dass jeder Servicebus in einem Namespace existiert. Dieser Namespace ist ein logischer Container für Servicebusse. Um zu überprüfen, ob der Queue-Servicebus korrekt erzeugt wurde, navigiere in den `sbnsforexample-queue`. 
![Servicebus Queue - Namespace 1 Übersicht](images/demo-portal/sb-queue/demo-portal-sb-queue-namespace-overview.PNG)

In der Sidebar gibt es den Unterpunkt `Entities`. Navigiere zu `Queues`. Darin sind alle Queues des Servicebus-Namespaces enthalten.
![Servicebus Queue - Queues](images/demo-portal/sb-queue/demo-portal-sb-queues.PNG)

Nach einem Klick auf `example-queue` Servicebus werden folgende Informationen dazu angezeigt.
![Servicebus Queue - Queue](images/demo-portal/sb-queue/demo-portal-sb-queue-overview.PNG)

Soweit scheint die Servicebus-Queue korrekt erzeugt worden zu sein. 

Navigiere zurück zu der Ressourcengruppe. Das geht über verschiedene Wege. Oben ist der Ressourcenpfad angezeigt. Klicke dort auf `example-resourcegroupname`. 
![Navigation zurück zur Ressourcengruppe](images/demo-portal/demo-portal-navigate-back-to-resourcegroup.PNG)

Falls man sich in Azure verliert, kommt man immer über die Sidebar über `Resource groups` zurück zu den Ressourcengruppen.

Nun wollen wir den zweiten Servicebus überprüfen. Dazu klicke auf `sbnsforsbtopforexample-subscription` und wähle in der Sidebar `Topics` aus. Hier sollte das Topic `sbtopforexample-subscription` angezeigt werden. 
![Servicebus Pubsub - Topics](images/demo-portal/sb-pubsub/demo-portal-sb-pubsub-topics.PNG)

Klicke darauf. 
Hier gibt es in der Sidebar den Unterpunkt `Subscriptions`. Darin ist unsere Subscription `example-subscription`, die wir im Input angegeben haben. Wähle diese aus. 
![Servicebus Pubsub - Subscription](images/demo-portal/sb-pubsub/demo-portal-sb-pubsub-subscription.PNG)

Nun haben wir herausgefunden, dass der zweite Servicebus ebenfalls korrekt angelegt wurde.

Navigiere zurück zur Ressourcengruppe.

Nun wollen wir die zwei Functionapps überprüfen. Navigiere zur Functionapp `exampletutorialfuncapp1`. 
![Functionapp1](images/demo-portal/functionapps/demo-portal-functionapp1-overview.PNG)

In der Sidebar gibt es den Unterpunkt `Functions`. Darin sollten folgende Functions enthalten sein:
![Functionapp1 - Functions](images/demo-portal/functionapps/demo-portal-functionapp1-functions.PNG)

Navigiere nun zurück zur Ressourcengruppe und überprüfe die zweite Functionapp `exampletutorialfuncapp2`. Unter `Functions` sollten folgende Elemente angezeigt werden:
![Functionsapp2 - Functions](images/demo-portal/functionapps/demo-portal-functionapp2-functions.PNG)

Zum Schluss überprüfen wir noch den ServicePrincipal. Dieser ist eine Ressource, über die AzureLaunch sich gegenüber dem Azure Resource Manager authentifiziert. Ohne diese Berechtigung ist AzureLaunch nicht autorisiert, die generierten Functionapps zu deployen. In der Sidebar gibt es das Untermenü `Azure Active Directory`. In der nun sichtbaren Sidebar gibt es einen Unterpunkt `App registrations`. Hier sollte die Ressource mit dem Namen `example-serviceprincipal` aufgelistet sein. 
![Serviceprincipal](images/demo-portal/service-principal.PNG)

Nun müssen wir nachschauen, ob dieser eben angelegte Service Principal auch berechtigt ist, Functionapps zu deployen. Dazu navigieren wir zu unserer Subscription. Verwende die Suchleiste und suche nach `subscriptions` und wähle deine Subscription aus. Navigiere über die Sidebar zu `Acces control (IAM)`. Hier gibt es einen Reiter `Role assignments`. Dort sollte der Service Principal mit dem Namen `example-serviceprincipal` angezeigt werden (mit der Rolle Owner).
![RBAC](images/demo-portal/serviceprincipal-rbac.PNG)

Was bedeutet das? 

Das Azure Active Directory ist ein Identitätsdienst, der rollenbasiert Berechtigungen an Nutzer oder Nutzergruppen verteilen kann. Da die Ressourcenstruktur hierarchisch organisiert ist, kann man solche Berechtigungen auf verschiedenen Ebenen verteilen. Wir haben den Service Principal auf Subscription-Ebene als Owner eingetragen, womit er für automatisierte Deployments authorisiert ist.
Ausführlichere Informationen zu rollenbasierter Zugriffststeuerung (Role Based Access Control - RBAC) ist [hier](https://learn.microsoft.com/de-de/azure/role-based-access-control/overview) zu finden.

Jetzt wissen wir mit Sicherheit, dass die von uns angegebenen Ressourcen korrekt angelegt wurden. 

### Weitere angelegte Ressourcen

In der Ressourcengruppe sind jedoch noch andere Komponenten enthalten. Woran liegt das?

Es gibt für beide Functionapps jeweils eine Ressource mit dem Typ `Application Insights`. Die Application Insights sind eine Analyse-Ressource für die jeweilige Functionapp, die Metriken und Logs der Functionapp bereitstellt. Hier können wir später die Funktionalität der Ressourcen überprüfen.

Des weiteren gibt es für jede Functionapp einen `Storage account`. Ein Storage Account ist eine Speicherressource, welche verschiedene Arten von Speicher beinhalten kann. Damit eine Functionapp gehostet werden kann, muss deren ausführbarer Inhalt in einem Storage account abgelegt werden.

Es gibt noch eine Ressource vom Typ `App Service plan`. Es ist möglich, Functionapps verschieden zu konfigurieren oder in einer gemeinsamen Konfiguration zusammenzufassen. Der App Service Plan enthält zum Beispiel Informationen über Pricing. Den Namen `example-aspname` haben wir in unserem Inputfile angegeben.

## Testen der Functionapp Ressourcen

Je nachdem, ob wir AzureLaunch mit normalen oder lokalem Deploymentmodus gestartet haben, müssen wir die Ressourcen anders testen.

### Normaler Deploymentmodus

Nach Ausführung im normalen Deploymentmodus möchten wir nun unser System testen. Dazu schauen wir uns nacheinander alle drei im Graphen hinterlegten Kanten an.

```json
{
	"node1": "example-subscription",
	"node2": "exampletutorialfuncapp1",
	"type": "read"
}
```

Hier wollten wir eine Functionapp mit dem Namen `exampletutorialfuncapp1`, die getriggert wird, sobald über die Subscription `example-subscription` eine Nachricht vorhanden ist. Diese wird von der Functionapp konsumiert, ist nach der Verarbeitung also nicht mehr auf dem Servicebus.

Wir wollen nun eine Nachricht auf den Servicebus legen. Dazu öffnen wir einen zweiten Tab. Im ersten Tab navigieren wir zur Functionapp `exampletutorialfuncapp1` und zur Function `trigger1`. Unter `Monitor` und danach `Logs` können wir nun den Live-Log der Function verfolgen. 
![Functionapp1 - Trigger1 Log](images/test-normal-deploymentmode/test-normal-deploymentmode-empty-log.PNG)

Im zweiten Tab navigieren wir zu der Servicebus Subscription `example-subscription`. Unter `Service Bus Explorer` kann man nun Nachrichten verteilen. Über `Send messages` öffnet man ein Fenster mit Textfeld. 
![Servicebus - Subscription Service Bus Explorer](images/test-normal-deploymentmode/test-normal-deploymentmode-pubsub-servicebusexplorer.PNG)

Tippe eine beliebige Nachricht in das Textfeld und sende sie ab. Wechsel nun den Tab. Hier ist nun eine geloggte Nachricht zu sehen, die den Text enthält, den wir aus dem Service Bus Explorer versendet haben.

![Functionapp1 - Trigger1 Log](images/test-normal-deploymentmode/test-normal-deploymentmode-pubsub-servicebus-log.PNG)

Unsere Functionapp wurde also wie erwartet von einer einkommenden Nachricht getriggert.

Nun wollen wir diese Kante testen:

```json
{
	"node1": "example-queue",
	"node2": "exampletutorialfuncapp1",
	"type": "read"
}
```

Um den zweiten Servicebus zu testen gehen wir genauso vor. Navigiere in einem Tab in der `exampletutorialfuncapp1` zur Function `trigger2` und öffne den Log. Navigiere im zweiten Tab zum Service Bus Explorer der `example-queue` und sende eine beliebige Nachricht. Im Log der Function sollte diese ebenfalls auftauchen.

Jetzt wollen wir die letzte Kante testen.

```json
{
	"node1": "exampletutorialfuncapp1",
	"node2": "exampletutorialfuncapp2",
	"type": "http-get"
}
```

`exampletutorialfuncapp1` soll hier `exampletutorialfuncapp2` per http-get aufrufen. Öffne zum Testen die Functionapps in einem eigenen Tab. Die `exampletutorialfuncapp1` hat einen Trigger mit dem Namen `client1`. Dieser Trigger sendet bei Aktivierung einen Request an `exampletutorialfuncapp2`. Im Trigger gibt es den Button `Get Function Url`. Kopiere diese. 
![Functionapp1 - Client1 Url](images/test-normal-deploymentmode/test-normal-deploymentmode-functionapp1-client1-url.PNG)

Öffne diese in einem neuen Tab im Browser. Es sollte folgende Antwort zu sehen sein: 
![Functionapp1 - Client1 Result](images/test-normal-deploymentmode/test-normal-deploymentmode-functionapp1-client1-result.PNG)

Navigiere im zweiten Tab zur `exampletutorialfuncapp2` in die Function `trigger1` und schau in den Log. Wiederhole nun den Request von `exampletutorialfuncapp1`. Es sollte hier eine Nachricht geloggt werden.
![Functionapp2 - Trigger1 Log](images/test-normal-deploymentmode/test-normal-deploymentmode-functionapp2-trigger1-log.PNG)

Was ist gerade passiert? 
Wir haben einen Get Request an `https://exampletutorialfuncapp1.azurewebsites.net/api/client1` also an Functionapp1 gestellt. Dieser Trigger ruft Functionapp2 unter `https://exampletutorialfuncapp2.azurewebsites.net/api/trigger1` auf. Der Aufruf ist ein Get Request und triggert Functionapp2. 

Beide Functionapps sind also über diese Schnittstelle miteinander verbunden.

### Lokaler Deploymentmodus

Das Testen im lokalen Deploymentmodus erfolgt nur teilweise über das Portal. Das Senden der Servicebus Nachrichten ist identisch mit der beschriebenen Vorgehensweise.

Im lokalen Deploymentmodus öffnet sich für beide Functionapps jeweils eine Powershell, in der die generierten Anwendungen gestartet werden.

Man sieht hier auch die angebotenen Endpunkte. Nachdem beide Anwendungen erfolgreich gestartet worden, können die Nachrichten auf den Servicebus gelegt werden. Anstatt im Portal nach dem Function Log zu suchen, sieht man den Log im geöffneten Log Powershell Fenster.

Der Aufruf des Triggers für die Http-Schnittstelle erfolgt ebenfalls über den Browser (oder natürlich über Postman). Die zu verwendende URL ist nach Start der Anwendung zu sehen. Für denselben Aufruf, den wir im normalen Deploymentmodus ausgeführt haben, wird der `client1` Endpunkt gewählt. 
![Lokaler Deploymentmodus - Startup](images/test-local-deploymentmode/test-local-deploymentmode-powershell-startup.PNG)

## Betrachtung der generierten Functionapp Projekte 

Nachdem AzureLaunch ausgeführt wurde, sind die generierten Projekte im Tempverzeichnis zu finden. Das Tempverzeichnis ist im Dateiexplorer zu finden, indem man `%temp%` in die Kopfzeile eingibt und bestätigt. In diesem Verzeichnis gibt es einen Ordner `azure-generated-files`. 

In diesem Ordner befinden sich für jede Functionapp ein Ordner sowie eine Datei `logOutput.txt`. 

Beide Projektordner können mit einer Entwicklungsumgebung geöffnet werden. Das Projekt für `exampletutorialfuncapp1` sieht so aus:
![Project Functionapp1](images/generated-code/Functionapp1-project.PNG)

Im Source-Verzeichnis befindet sich der Code für die Functions. 

Hinweis: Der generierte Code ist unter Umständen nicht formatiert. Das kann durch eine geeignete Entwicklungsumgebung übernommen werden, um den Code besser lesen zu können (zum Beispiel `Alt+Shift+L` in IDEA IntelliJ). Da es auch ohne optisch ansprechende Formatierung gültiger Java-Quellcode ist, stört es den Compiler natürlich nicht.

Beachte die (von IDEA IntelliJ gelb dargestellten) Annotationen. Die Annotation `@FunctionName` über der Funktionssignatur enthält einen innerhalb des Projekts eindeutigen Namen. Die Annotationen für die Trigger zeigen, welchen Triggertyp verwendet wird.
![Function Code](images/generated-code/Functionapp1-code.PNG)

Die Datei `pom.xml` im Rootverzeichnis ist ebenfalls interessant. Die Datei definiert ein Maven-Projekt. Hier stehen Metadaten des Projekts (`<groupId>, <artifactId>, <version>, ...`), Abhängigkeiten (`<dependency>`) und auch Informationen über das Deployment. Für das Deployment wird das Plugin `azure-functions-maven-plugin` verwendet. Unter build -> plugins -> azure-functions-maven-plugin siehst du, wie zum Beispiel Ressourcengruppenname und Appserviceplanname angegeben werden.

Im XML-Tag `appSettings` sind die Verbindungen angegeben, die Functionapp1 braucht, um mit anderen Komponenten zu kommunizieren. Die Verbindungen sind als Key-Value Paare abgelegt. Auch die Authentifizierung als Service Principal ist hier zu finden.

Für das Deployment werden diese Verbindungen aus der `pom.xml` verwendet. Für das lokale Betreiben der Functionapps wird die Datei `local.settings.json` verwendet. Diese Datei befindet sich im Rootverzeichnis des Functionapp-Projekts.

## Logs

### Kurzer Log auf der Kommandozeile

Während der Ausführung per Kommandozeile werdem dem Nutzer die einzelnen Schritte geloggt. Ein solcher Schritt beginnt mit `PSTaskname: ` für einen PowershellTask oder `JTaskname` für einen JavaTask und enthält eine kurze Beschreibung des Tasks, sowie einen ExitCode.

### Ausführlicher Log im Tempverzeichnis

Im Tempverzeichnis befindet sich die Date `logOutput.txt`. Hier sind die Schritte ausführlich aufgeschlüsselt. Falls der Schritt ein Befehl war, der in Powershell ausgeführt wurde, ist dessen Log und eventuelle Fehler ebenfalls enthalten.

Falls die Ausführung von AzureLaunch abbricht, kann hier eine genauere Untersuchung der Fehlerursache vorgenommen werden.

Falls im lokalen Deploymentmodus generierte Functions neu gestartet werden sollen, soche im Log nach 