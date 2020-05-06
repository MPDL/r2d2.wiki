Code Reviews sind ein wichtiges Mittel, um die Qualität des Codes sicherzustellen.

Bei der Durchführung eines Code Reviews sollten folgende Fragen berücksichtigt werden.

### Grundlegende Fragestellungen

Diese grundlegenden Fragen sollten bei jedem Code Review überprüft werden:

1. Implementiert der Code den Entwurf vollständig und korrekt? (Ticketabgleich)
2. Fügt sich der Code gut in die bestehende Anwendungs-Architektur ein?
3. Entspricht der Code den Codierungsstandards? (Coding Guidelines)
4. Sind die Änderungen im Ticket und im Code ausreichend dokumentiert?
5. Ist die Funktionalität des Codes ausreichend durch automatisierte Tests abgesichert?

### Weitere Aspekte

Die folgenden weiteren Fragestellungen werden in „Praxiswissen Softwaretest - Test Analyst und Technical Test Analyst“ <sup>1</sup> beschrieben.
Diese können als weitere Orientierungshilfe beim Code Review dienen.

1. Code-Struktur
   * Gibt es Auffälligkeiten in der Codestruktur?
   * Ist der Code gut strukturiert? Einheitlicher Stil? Konsistent formatiert?
   * Gibt es übrig gebliebenen, nicht aufgerufenen oder unnötigen Code? Unerreichbaren Code?
   * Gibt es Code, der durch Aufrufe von externen, wiederverwendbaren Komponenten oder Bibliotheksfunktionen ersetzt werden kann?
   * Gibt es wiederholte Codeblöcke, die zusammengefasst werden können?
   * Werden Variablen oder Konstanten statt „magischer Zahlen“ verwendet?
   * Gibt es übermäßig komplexe Module (Klassen, Methoden), die umstrukturiert oder in mehrere Module aufgeteilt werden können? 
   * Gibt es redundante oder nicht verwendete Variablen?

2. Dokumentation
   * Genügt die Dokumentation den gültigen Standards?
   * Ist der Code deutlich und angemessen mit leicht zu pflegenden Kommentaren dokumentiert?
   * Stimmen alle Kommentare mit dem Code überein?

3. Variablen
   * Sind alle Variablen sauber definiert und haben sie aussagekräftige, einheitliche und unmissverständliche Namen?

4. Schleifen und Verzweigungen
   * Sind alle Schleifen, Verzweigungen und logischen Konstrukte vollständig, korrekt und ordnungsgemäß?
   * Werden in if-elseif-Ketten als Erstes die häufigsten Fälle geprüft?
   * Sind alle Fälle mit if-elseif- oder case-Blöcken abgedeckt, auch mit else- und default-Klauseln?
   * Verfügt jede case-Anwendung über einen default-Fall?
   * Sind die Bedingungen zur Beendigung einer Schleife offensichtlich und in jedem Fall erreichbar?
   * Sind Indizes korrekt initialisiert, und zwar unmittelbar vor der Schleife?
   * Können Anweisungen, die innerhalb der Schleife stehen, nach außen verlagert werden?
   * Wird im Schleifencode darauf verzichtet, die Indexvariable zu bearbeiten oder sie beim Verlassen der Schleife zu verwenden?

5. Defensive Programmierung
   * Sind Indizes und Zeiger auf die Grenzen von Arrays, Datensätzen und Dateien geprüft?
   * Werden importierte Daten und Eingabeargumente auf Gültigkeit und Vollständigkeit geprüft?
   * Sind alle Ausgabevariablen zugewiesen?
   * Werden in allen Anweisungen die richtigen Datenelemente bearbeitet?
   * Werden für den Gerätezugriff Timeouts und Maßnahmen zum Abfangen von Fehlern verwendet?
   * Wird vor dem Zugriff auf Dateien geprüft, ob sie auch vorhanden sind?

### Referenzen

1. Bath, G., McKay, J., Praxiswissen Softwaretest. Test Analyst und Technical Test Analyst, 3. üb. Auflage, Dpunkt.verlag, 2015, S 479 ff.