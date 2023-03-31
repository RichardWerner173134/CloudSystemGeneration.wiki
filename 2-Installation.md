# Notwendige Software zum Verwenden von AzureLaunch
  * **Windows**<br>
AzureLaunch wurde auf einem Windows 10 System entwickelt und getestet. Die Verwendung auf anderen Betriebssystemen wird im aktuellen Stand nicht unterstützt. 
  * **Windows Powershell**<br>
AzureLaunch verwendet intern an verschiedenen Stellen Powershell, um mit dem Azure Resource Manager zu kommunizieren. Es wird vorausgesetzt, dass Powershell installiert ist. Auf Windows Systemen ist Powershell bereits vorinstalliert. Zum Entwickeln und Testen wurde Windows Powershell 5.1 verwendet. Hinweise zur Installation sind hier zu finden: [Windows Powershell](https://learn.microsoft.com/de-de/powershell/scripting/windows-powershell/install/installing-windows-powershell?view=powershell-7.3)
  * **Azure Powershell Modul**<br>
Azure Powershell ist ein Powershell Modul, welches viele nützliche Funktionalitäten mitbringt, einfach und schnell mit dem Azure Resource Manager zu interagieren. AzureLaunch verwendet dieses Modul. Hinweise zur Installation sind hier zu finden: [Azure Powershell](https://learn.microsoft.com/de-de/powershell/azure/install-az-ps?view=azps-9.5.0)
  * **Function Core Tools**<br>
AzureLaunch unterstützt einen lokalen Deployment-Modus. Damit kann der generierte Code auf dem Hostsystem ausgeführt werden. Dazu werden die Azure Functions Core Tools benötigt. Empfohlen ist Version 4.x. Hinweise zur Installation sind hier zu finden: [Azure Functions Core Tools](https://learn.microsoft.com/de-de/azure/azure-functions/functions-run-local?tabs=v4%2Cwindows%2Ccsharp%2Cportal%2Cbash)
  * **Maven**<br>
Der generierte Azure Functions Code bildet ein Maven Projekt. Um das generieren, bauen und deployen zu können, muss Maven installiert sein. Empfohlen ist Version 3.9.1. Hinweise zur Installation sind hier zu finden: [Maven](https://maven.apache.org/download.cgi)
  * **JRE**<br>
AzureLaunch ist in Java implementiert. Damit die Anwendung auf dem Hostsystem ausgeführt werden kann, muss ein Java Runtime Environment installiert sein. Java 11 ist empfohlen. Da der generierte Code lokal betrachtet werden und gegebenenfalls angepasst werden kann, ist empfohlen ein Java Development Kit zu installieren. Hinweise zur Installation sind hier zu finden: [Java Development Kit](https://www.oracle.com/de/java/technologies/javase/jdk11-archive-downloads.html). Eine Entwicklungsumgebung ist nicht zwingend erforderlich. Zur Analyse des generierten Codes ist eine Java-Entwicklungsumgebung jedoch empfohlen. Gut geeignet dafür ist [IntelliJ IDEA](https://www.jetbrains.com/de-de/idea/) mit dem [Azure Toolkit Plugin](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij).
  
# Hinweise zur Einrichtung der Software

## Neues Microsoft Azure Konto anlegen
Damit Ressourcen in der Cloud angelegt werden können, wird ein Konto in der Azure Cloud benötigt. Für den Einstieg in die Cloud bietet Microsoft neuen Kunden zwei verschiedene Möglichkeiten an, sich in Azure auszuprobieren: 
  * Studenten erhalten einen kostenlosen Account mit 100$ Guthaben: [Hier](https://azure.microsoft.com/de-de/free/students/)
  * Neue Kunden erhalten einen Account mit 200$ Guthaben: [Hier](https://azure.microsoft.com/de-de/free/)

Beide Modelle erlauben die kostenlose Nutzung der Azure Cloud. Die Auswahl an verwendbaren Diensten ist zwar eingeschränkt, jedoch sind sehr viele Dienste in dieser Auswahl enthalten. Das Guthaben kann verbraucht werden. Nach Verbrauch des Guthaben entstehen keine automatischen Kosten. Man muss danach neues Guthaben beantragen. Das sollte jedoch kein Problem darstellen, da bei Verwendung der Anwendung kaum Gebühren entstehen.

## Subscription mit Azure Powershell Modul verbinden  

Nachdem die Anmeldung erfolgt ist, kann man sich unter [portal.azure.com](https://portal.azure.com) anmelden. In der Suchleiste kann man nun nach `subscriptions` suchen. In der nun angezeigten Ansicht sollte die kostenlose Lizenz eingetragen sein (zum Beispiel `Azure for Students` mit zugehöriger ID). 

Um AzureLaunch korrekt nutzen zu können, müssen Powershell und das eben angelegte Konto verbunden werden. Das ist möglich, indem man eine Powershell-Konsole öffnet und folgenden Befehl ausführt:
`Connect-AzAccount`
Danach öffnet sich ein Authentifizierungsdialog, bei dem man sich mit dem angelegten Azure-Konto authentifiziert. Danach wählt Azure Powershell automatisch die korrekte Subscription aus. Der Konsolenoutput sollte so aussehen: <br>
![Connect-AzConnet](images/Connect-AzAccount.PNG)