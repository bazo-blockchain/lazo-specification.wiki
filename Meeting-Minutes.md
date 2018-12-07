12 - MS5: Documentation and Finalization
----------------------------------------
### 05.12.2018 - 10:15 - 11:00
Participants: Thomas Bocek, Keerthikan Thurairatnam, Remo Pfister

#### Agenda
- Abstract
- Poster

11 - MS4: AntLR Grammar
------------------------------------
### 28.11.2018 - 10:15 - 11:00
Participants: Thomas Bocek, Keerthikan Thurairatnam, Remo Pfister

#### Agenda
- Parser Completed
- EBNF can be created automatically from ANTLR grammar

#### Questions
- Publish current Lazo Specs online?

10 - MS4: AntLR Grammar
------------------------------------
### 21.11.2018 - 14:00 - 15:00
Participants: Thomas Bocek, Keerthikan Thurairatnam, Remo Pfister

#### Agenda
- AntLR Grammar & Tests
- Payable address of Solidity v5.0
- Presentation

#### Questions
- In der Domainanalyse sagen wir das wir Code-Beispiele oft kopieren oder umschreiben. Müssen wir jedes Code Beispiel markieren/zitieren oder reicht das aus?

#### Decisions
- Document the reasoning why pre and post conditions are above function heads
- Account interface is not needed because Payable can be used instead of it
- Lazo source files are encoded in ASCII, not in UTF-8

9 - MS4: AntLR Grammar
------------------------------------
### 14.11.2018 - 10:15 - 11:15 
Participants: Thomas Bocek, Keerthikan Thurairatnam, Remo Pfister

#### Agenda
- AntLR Grammar
- Tests

#### Questions
- File extension: `.lazo`, `.lz`, `.la` ?
- Suggestion for presentation content

#### Decisions
- File extension: `.lazo`
- Presentation language is English. 
  - Content: Procedure and language features
- EBNF (ISO/IEC 14977 standard) is not required. AntLR Grammar file is enough since it is similar to EBNF and verified with tests. If possible, generate EBNF from AntLR rules.

8 - MS4: EBNF Syntax & Verification
------------------------------------
### 07.11.2018 - 10:15 - 11:15 
Participants: Thomas Bocek, Keerthikan Thurairatnam, Remo Pfister

#### Agenda
- AntLR Rules
- Error Handling

#### Questions
- Name: Lazo (derived from Lasso).
  * L stands for Language
  * azo: similar suffix like in Bazo
- Recommended indentation: 2 or 4 spaces?

#### Decisions
- Indentation: 4 spaces
- No try catch. Always revert
- Doc: Security issues --> security concerns
- Try to use "Newline" as separater instead of semicolon.
- If no time left, checker rules could be omitted.

7 - MS3: Language Design
-------------------------
### 31.10.2018 - 10:15 - 11:15 
Participants: Thomas Bocek, Keerthikan Thurairatnam, Remo Pfister

#### Agenda
- Units
- Fallback function
- Error Handling
- Polymorphism

#### Questions
* What's the default gas limit in Bazo? In Solidity, it is 2300.
* Prohibit low level calls `someAddress.call.value(100)(bytes4(sha3("deposit()")))`. Instead use interface to call a method in a contract
* New syntax suggestion for ranged-loop
```
/ from 1 to 10 increment by 2
for (x : 1 => 10 by 2) {
    // x will be [1, 3, 5, 7, 9]
}
```

#### Decisions and next steps
- No semicolon `;`. Statements are separated by a new line
- There is no fallback function.
- There is no special language feature for sending references. It should be done by parameters.
- `for`-loop: New syntax `1 to 10 by 2`
- No global send(), gas(), coins() methods. Pass the gas and coins as struct.
  * Contract: `contract.deposit().send(<<struct instance>>)`
  * EOA: `eoa.transfer().send(<<struct instance>>)`
- Exception:
  * new keyword for type `exception`, which is similar to struct syntax
  * TODO revert strategy

6 - MS3: Sprachdesign
---------------------
### 24.10.2018 - 10:15 - 11:15 
Teilnehmer: Thomas Bocek, Keerthikan Thurairatnam, Remo Pfister

#### Agenda
* Aktueller Stand der Sprachspezifikation
* Fragen abklären bezüglich 
  * Global Variables
  * Member Fields/Functions
  * Functions

### Fragen
* Hashing - Is sha3 function enough? Do we need other hash functions too?
* Signature Verification - Does Bazo also use something like ecrecover of Solidity? What params does it require?
* Switch-case Statement: Do we need that? Solidity doesn't it support either.
* `assert(bool condition)` - required?
* Map Iteration: Usually, there is no guarantee for deterministic iteration order. But in Blockchain, everything should be deterministic. So it should be handle specially to achieve consistent iteration (e.g. use array behind the scene to store keys)
* Account Abstraction requires changes in the Blockchain (new transaction) - We can write a small chapter about it. Könnte in der Sprache dann z.B. mit einer Annotation PaySelf umgesetzt werden, welche bezahlt, wenn die Pre-Conditions erfüllt sind.
* Owner is reserved keyword and is always set in constructor
* Unused variables lösen Compiler-Error aus (wie in Go)
* Handle external call errors (send): Should it be possible?

#### Entscheidungen und weiteres Vorgehen
* Sha3 is enough
* Signature Verification - use checkSig (generalized function) 
* [x] No Switch-Case
* [x] Assert is used but as a shortcut for if... throw
* [x] Use LinkedHashMap or sth. like this to make map iterable
* We will quickly explain Account Abstraction and propose a possible syntax for it but will not go into further detail
* Reserve owner keyword
* Unused variables lösen Compiler Error aus
* Kein new keyword um Contracts zu erstellen
* Pro File nur 1 contract keyword
* Kein selfdestruct -> Kann via Preconditions gemacht werden
* Builder verwenden für value und gas bei send()
* [x] msg und tx verwenden, tx hat noch gas
* Lambdas werden vorerst nicht unterstützt
* Keine mehrdimensionalen Arrays
* Limite bei Range ist durch Int begrenzt
* Keine Imports/Libraries

***

5 - MS3: Sprachdesign
---------------------
### 17.10.2018 - 10:15 - 11:15 
Teilnehmer: Thomas Bocek, Keerthikan Thurairatnam, Remo Pfister

#### Agenda
* Aktueller Stand der Sprachspezifikation
* Fragen abklären bezüglich die Typen

### Fragen
* Float numbers?
* Metadata - How does the VM know about the type information when executing opcodes?
* BA Documentation

#### Entscheidungen und weiteres Vorgehen
* Float numbers will not be supported
* Integer Literals have a max length of 256 bit
* Integers can be expressed as dec or hex literals
* Cycle checks are required in the VM, CPS is not required
* Variables are internal (always) and functions are public by default but can be internal
* Multiple Return Values should be supported (max. 3 return values)
* Analyse Error Handling and find solution
* Variables are default initialized
* No Null
* Compiler should not generate metadata, compiler checks if conditions are met

***

4 - MS2: Genaue Analyse
-------------------------
### 10.10.2018 - 10:15 - 11:15 
Teilnehmer: Thomas Bocek, Keerthikan Thurairatnam, ~~Remo Pfister~~

Verifikation von Contracts ist möglich (Proof Contracts will terminate)

#### Agenda
* Abschluss Milestone 2
* Anforderungsanalyse & Domainanalyse präsentieren
* Contract Examples
* Änderung von Milestones: MS3 Sprachcharakteristiken **und** Sprachspezifikation
* Weiteres Vorgehen festlegen

#### Entscheidungen und weiteres Vorgehen
* For-each loop für Arrays und Maps (z.B. `foreach(int i: array)`)
* Continuation vereinfachen --> keine Zusätzliche `continuation` keyword notwendig. Mit Checker überprüfen, dass es nach send Statement keine Assignment-Statements vorkommen. Mehrere Send-Statements nacheinander sind aber möglich.
* Hashing(keccak256) und Signatur Funktionen sind gewünscht.
* Unterschiedliche Int-Typen (int32, int64 etc.) sind nicht notwendig. Ein Integer-Typ (Int/BigInt) reicht.
* Version: Keyword muss nicht "pragma" heissen, lieber "version".

#### Durchdachte Features, jedoch verworfen.
* Option(Some/None in Scilla), Optional(Java), Nullable(int? in C#): Ein contract ruft eine andere Funktion, welche ein return Typ hat. Was ist wenn diese Funktion aus irgeneinem Grund (e.g. zu wenig Balance) keine sinnvolle Return-Value zurückgeben kann? Was gibt er zurück? --> Aktuell simple halten (z.B. Exception)

***

3 - MS2: Genaue Analyse
-------------------------
### 03.10.2018 - 10:15 - 11:15 
Teilnehmer: Thomas Bocek, Keerthikan Thurairatnam, Remo Pfister

Bei dieser Sitzung ging es vorallem um ein Statusupdate zum laufenden Milestone und offene Fragen zu beantworten. Ausserdem haben wir bereits einige Sprachspezifikationen besprochen und festgelegt in welche Richtung wir uns bewegen wollen.

#### Agenda
* Einführung in den aktuellen Milestone
* Domainanalyse präsentieren
* Gefundene Schwachstellen/Unschönheiten der analysierten Sprachen präsentieren und mögliche Verbesserungen vorschlagen
* Weiteres Vorgehen festlegen

#### Fragen
* ABI - Was für Anwendungsfälle gibt es für ABI.encode()? Kann in Application gemacht werden, Smart Contracts brauchen das eigentlich nie - weglassen.
* Libraries - Werden Libraries in der Praxis oft eingesetzt? Wenn es selten gebraucht wird macht es vielleicht keinen Sinn. - Libraries werden zu selten gebraucht. Support vorerst weglassen.
* Muss man im Compiler die Gas Costs beachten? - Nein.
* Wird Rekursion in der Sprache gewünscht? Prinzipiell kann alles mit Loops gemacht werden und Rekursion macht die Sprache unleserlicher/komplexer (muss irgendwann Enden) - Rekursion wird nicht explizit gewünscht.
* Use Case für Fallback Function? - Geld auf Contract überweisen (Contract aufladen), ist einfach und bequem.
* Sind Pragmas gewünscht, oder soll die Sprache Backward Compatible sein in den Majors? - Pragmas sind gut.

#### Entscheidungen und weiteres Vorgehen
* AccountAbstraction könnte noch ein interessantes Konzept sein - schauen wir uns mal an und überlegen ob und wie wir dies umsetzen könnten.
* Die existierende Sprache basiert auf Solidity, sobald wir von Solidity abweichen, werden diese Entscheidungen mit Begründung festgehalten.
* 

**Design Entscheidungen für die Sprache basierend auf dem Vorschlag:**
* Lambda Support - Lambda sind handlich und Solidity unterstützt dies in Zukunft ebenfalls
* Es gibt Fallback Functions. Wenn diese nicht definiert wird, dann wird reverted. Wenn die Fallback Function definiert ist, wird dies verwendet (wie Solidity). Benutzer sollen eine Referenz übergeben können, um sich zu identifizieren, so können Sie mehrmals die Fallback Funktion aufrufen ohne dass sie x verschiedene Adressen brauchen wie aktuell bei Solidity.
* Statt den beiden keywords view und pure reicht ein Keyword, da es für den gas price keinen Einfluss hat und wirklich sicherer macht es die Sprache nicht.
* Payable als Annotation
* Keine modifiers, dafür aber Annotation für Pre- und Postcondition
* Units (ausser Zeit units) werden entfernt
* BigInt verwenden
* Keine unbenutzten Function Parameters
* Kein Overloading, da wir wie in Python default params unterstützen
* Storage und Memory keywords genauer analysieren, eventuell können wir sie weglassen wenn die VM das ganze bereits gas-effizient handelt. ZB. Am Ende vom Contract persistieren.
* Mappings sollen iterierbar sein
* Block Scoping statt Function Scope
* Negative Array Index implementieren
* Vererbung wird entfernt Alternative: Composition
* Getter Funktionen sollen nicht von Compiler generiert werden, lieber contract.variable
* Inline Assembly ist Legacy und soll nicht supported werden
* Keine Boundary Checks beim einfügen bei arrays, das geht immer. Nur bei access prüfen.
* Kein Operator Overloading
* ABI Functions weglassen
* Libraries weglassen
* Rekursion weglassen wenn nicht zwingend benötigt
* Pragmas statt Backward Compatibility
* Besseres Error Handling -> Catching und Handling von Errors in Contracts ermöglichen
* Contracts können nicht auf Events hören

***

2 - MS1: Projektplan & Grobanalyse
----------------------------------
### 25.09.2018 - 10:15 - 11:00 
Teilnehmer: Thomas Bocek, Keerthikan Thurairatnam, Remo Pfister

#### Agenda
* Projektplan (inkl. Risikoanalyse) kurz vorstellen
* Resultat der Grobanalyse besprechen
* Fragen abklären
* Zeitmanagment
* Nächste Schritte

#### Fragen
* [x] Bewertungskriterien
* [x] Kleine Einführung in Bazo
* [x] Die Studierenden müssen ihre Arbeitsaufwände erfassen. (Seite 4 - Abläufe und Regelungen)
* [x] Die Beurteilungskriterien (Schema, Elemente) sind den Studierenden zu Beginn der Arbeit mitzuteilen.
* [x] Persönliche Berichte: Jede Woche oder ganz am Schluss mit der Abgabe?
  * Am Schluss erstellen. 
  * In der Präsentation ein Slide machen mit "Lesson learned" (Was war gut und was nicht?)
* [x] Wir benötigen noch die Anforderungen an die Sprache. Soll sie z.B. Turing Complete sein oder nicht?
* [x] In den Anforderungen steht Implementation - Vielleicht müsste man das noch etwas genauer spezifizieren. Ansonsten ist es etwas missverständlich 
* [x] Dokumente vor oder nach der Sitzung für den Feedback schicken?
  * Nachher als PDF schicken

#### Entscheidungen und weiteres Vorgehen
* Thomas wird die Anforderungen genauer spezifizieren und Bewertungskriterien zustellen.
* Thomas Zugriff auf GitHub geben und andere Dokumente (Projektplan, Risikomangement, Vergleich der Sprachen) als PDF schicken.
* Die Sprachen Solidity, Vyper und Scilla genauer analysieren wobei Solidity vermutlich als Grundlage dienen wird und anhand der Analyse der anderen Sprachen verbessert werden soll.
* Am Ende der Analyse Beispiele für die neue Sprache erstellen.
* Name für die Sprache?

***
1 - Besprechung Projektumfang, Nächste Schritte und Fragen
-------------------
### 19.09.2018 - 10:15 - 11:00
Teilnehmer: Thomas Bocek, Keerthikan Thurairatnam, Remo Pfister

In dieser Sitzung ging es darum, den Umfang der Studienarbeit abzustecken und das weitere Vorgehen sowie offene Fragen zu klären.

#### Umfang der Studienarbeit:
Die Teilnehmer einigten sich darauf, das der Fokus der Studienarbeit auf dem Wissensaufbau im Bereich Smart Contract Programmiersprachen sowie der Analyse dieser liegt. Ziel ist es eine eigene Smart Contract Programmiersprache zu spezifizieren. Dazu gehören folgende Elemente:
* Spezifikation der Syntax (EBNF)
* Spezifikation der Semantik (Checker Rules)
* Spezifikation der Sprachcharakteristiken mit Begründung (funktional oder imperativ, statisch oder dynamisch typisiert usw.)
* Weitere Sprachspezifikationen wie Typen, Features, Syntax Examples, Modifiers usw.
* Error Handling

#### Vorgehen allgemein:
1. Um diese Studienarbeit umzusetzen, werden wir verschiedene existierende Smart Contract Programmiersprachen grob analysieren, kategorisieren und uns auf einige wenige (3-5 unterschiedliche Sprachen) einigen, welche wir dann genauer analysieren. Das dabei aufgebaute Wissen dient dann als Grundlage für die zu entwickelnde Spezifikation und die dafür getroffenen Entscheidungen.
2. Da wir uns wöchentlich zu Sitzungen treffen, verlangt Thomas keine Zeiterfassung, der Fortschritt wird über die Sitzungen kontrolliert.
3. Thomas wird uns noch ein Template für die Studienarbeit zukommen lassen, damit wir das Dokument in einer von ihm gewünschten Form aufbereiten können.
4. Es soll schlussendlich auch ein Github Repo mit einem README.md entstehen, welches die Arbeit beschreibt und wiederspiegelt, auch wenn wahrscheinlich kein Code produziert wird.

#### Ziele bis zur nächsten Sitzung:
1. Setup der Projektmanagementumgebung (Github, erste Issues erfassen, Dokumente vorbereiten, Sitzungsprotokolle schreiben
2. Verschiedene Programmiersprachen grob analysieren und kategorisieren, sodass wir uns bei der nächsten Sitzung auf die genauer zu analysierenden Sprachen einigen können.

***

0 - Kickoff Meeting
-------------------
### 03.09.2018 - 15:00 - 15:30 
Teilnehmer: Thomas Bocek, Keerthikan Thurairatnam, Remo Pfister

Bei dieser Sitzung ging es um das Projekt-Kickoff. Die Ausgangslage wurde durch Thomas spezifiziert, offene Fragen geklärt und der ungefähre Ablauf während der SA erklärt. Ein wöchentlicher Sitzungstermin wurde festgelegt.

#### Entscheidungen / Weiteres Vorgehen:
* Der genaue Projektumfang ist noch zu spezifizieren. Die Studierenden dürfen selbst auch einen Vorschlag für den Umfang machen. Der Dozent beurteilt dann, ob dies realistisch und umsetzbar ist und setzt dann in der nächsten Sitzung den Scope und hält diesen ebenfalls schriftlich fest.
* Es findet ab dem 19.09.2018 wöchentlich eine Sitzung um 10:15 statt um den aktuellen Stand abzufragen, das weitere Vorgehen zu klären und offene Fragen zu beantworten
* Die Studierenden verschaffen sich einen kurzen Überblick über die existierenden Programmiersprachen
* Die Studierenden machen einen Vorschlag für den Projektumfang