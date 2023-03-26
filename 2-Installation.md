* Was muss vorher installiert werden? (Links zur Installation, Kurzbeschreibung)
  * Windows
Die Anwendung wurde auf einem Windows 10 System entwickelt und getestet. Die Verwendung auf anderen Betriebssystemen wird im aktuellen Stand nicht unterstützt. 
  * Windows Powershell
Die Anwendung verwendet intern an verschiedenen Stellen Powershell, um mit dem Azure Resource Manager zu kommunizieren. Es wird vorausgesetzt, dass Powershell instsalliert ist. Auf Windows Systemen ist Powershell bereits vorinstalliert. Zum Entwickeln und Testen wurde Windows Powershell 5.1 verwendet. Hinweise zur Installation sind hier zu finden: https://learn.microsoft.com/de-de/powershell/scripting/windows-powershell/install/installing-windows-powershell?view=powershell-7.3 
  * Azure Powershell Modul
Azure Powershell ist ein Powershell Modul, welches viele nützliche Funktionalitäten mitbringt, einfach und schnell mit dem Azure Resource Manager zu interagieren. Die Anwendung verwendet dieses Modul. Hinweise zur Installation sind hier zu finden: https://learn.microsoft.com/de-de/powershell/azure/install-az-ps?view=azps-9.5.0
  * Function Core Tools
Die Anwendung unterstützt einen lokalen Deployment-Modus. Damit kann der generierte Code auf dem Hostsystem ausgeführt werden. Dazu werden die Azure Functions Core Tools benötigt. Empfohlen ist Version 4.x. Hinweise zur Installation sind hier zu finden: https://learn.microsoft.com/de-de/azure/azure-functions/functions-run-local?tabs=v4%2Cwindows%2Ccsharp%2Cportal%2Cbash
  * Maven
Der generierte Azure Functions Code bildet ein Maven Projekt. Um das generieren, bauen und deployen zu können, muss Maven installiert sein. Empfohlen ist Version 3.9.1. Hinweise zur Installation sind hier zu finden: https://maven.apache.org/download.cgi
  * JRE
Die Anwendung ist in Java implementiert. Damit die Anwendung auf dem Hostsystem ausgeführt werden kann, muss ein Java Runtime Environment installiert sein. Java 11 ist empfohlen. Da der generierte Code lokal betrachtet werden und gegebenenfalls angepasst werden kann, ist empfohlen ein Java Development Kit zu installieren. Hinweise zur Installation sind hier zu finden: https://www.oracle.com/de/java/technologies/javase/jdk11-archive-downloads.html

* Schritte zur Einrichtung
  * Azure Konto (Testlizenz, Studentenlizenz, Erklärung der Vorgehensweise, Beschreibung "Keine Angst vor Kostenfallen...")
  * Azure Subscription 
  * Verbindung von Azure und Powershell